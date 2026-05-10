___***TryHackMe Hammer Write-up***___

This document is a write-up for the following room: <https://tryhackme.com/room/hammer>

**Step 0: Configuration**

**Setting up the attack machine**

To better simulate a real-world scenario, we will add the target IP address to the hosts configuration file on the attacking machine.

![](./images/im01.png)

![](./images/im02.png)

**Step 1: Reconnaissance**

**Scanning the site**

Initially, we will scan the site using Nmap to gain a more thorough understanding of the services operational on the target server. To expedite the scanning process, an aggressive scan will be employed.

![](./images/im03.png)

The port scan reveals that the majority of the ports are closed, actively rejecting connection attempts with TCP RST packets. However, two ports are found to be open:
- Port 22, the standard port for SSH.
- Port 1337, a highly non-standard port, which may conceal a web server.

The subsequent phase involves a focused investigation of these two identified open ports. This will be accomplished by employing Nmap's version detection capability (-sV) and executing default security scripts (-sC).

![](./images/im04.png)

The analysis of the newly identified attack surface yields the following details:

- **Port 22 (SSH):**
  - **Version:** OpenSSH 8.2p1 Ubuntu 4ubuntu0.11.
  - **Inference:** This indicates the target is operating on a Linux distribution, most likely Ubuntu 20.04 (Focal Fossa), based on the specific OpenSSH version. This information is valuable for subsequent privilege escalation efforts, should a need arise to research relevant kernel exploits.
- **Port 1337 (HTTP):**
  - **Service:** Apache httpd 2.4.41. The initial hypothesis has been confirmed: this port hosts a concealed web server.
  - **Web Title:** The root page of this web server presents a "Login" form.
  - **Tech Stack:** The detection of a PHPSESSID cookie by Nmap confirms that the underlying web application utilizes PHP.

**Potential attack vector:** Nmap has flagged that the httponly attribute is not configured on the session cookie. This omission creates a potential vulnerability where, upon the discovery of a Cross-Site Scripting (XSS) flaw, an attacker could exploit JavaScript to exfiltrate an administrator's session cookie.

**Analyzing the landing page**

After gaining initial access, a critical reconnaissance phase involves a meticulous analysis of the target system's source code (HTML, JavaScript, CSS) to uncover hidden directories, files, or non-public information. This examination goes beyond a superficial review. Key areas for focused inspection include:

- **Developer Comments:** Search for comments that may disclose configuration details, temporary file paths (e.g., /temp/, /dev/), pre-production utilities, internal API endpoints, or inadvertently committed credentials. Version control references (e.g., .git, .svn) are also important leads.
- **Internal Paths:** Scrutinize how internal links and resource pointers are defined, looking for relative paths (e.g., ../assets/) and absolute paths that point to undocumented pages. Look for patterns and administrative-sounding file names.
- **Metadata and Headers:** Examine HTTP headers and HTML &lt;meta&gt; tags for information on the underlying server (e.g., Apache, NGINX), specific application technology (e.g., WordPress), versioning, or evidence of administrative/testing environments (e.g., /admin/, /test/). This narrows subsequent vulnerability research.
- **JavaScript Analysis:** Focus on JavaScript files, which often contain client-side routing, AJAX calls, hard-coded API keys, endpoints, hidden functions, or variables storing base URLs, tokens, or configuration file references.

Identifying these latent paths is essential for a productive, targeted directory and file enumeration, as unguided brute-force scans are inherently inefficient and readily detected. Consequently, source code analysis offers distinct strategic advantages:

- **Wordlist Refinement:** Custom-tailored wordlists based on discovered naming conventions.
- **Targeted Extension Prioritization:** Focus the scanner on relevant extensions (e.g., .php, .jsp) based on the identified technology stack.
- **Reduced Noise and Time:** A targeted approach minimizes superfluous requests, lowers the risk of triggering security systems, and speeds up the discovery of the application's full structure and exploitable assets.

In short, source code analysis transforms a broad search into a targeted, evidence-based operation, making subsequent directory enumeration highly effective.

![](./images/im05.png)

![](./images/im06.png)

This source code yields two significant indicators to build a tailored attack strategy:

- Developer Note: This note reveals the internal directory structure. It is now known that any concealed directories on this server are likely prefixed with hmr\_(as evidenced by the CSS link: /hmr_css/).
- Password Reset Endpoint: Password reset logic is known for its inherent difficulty in being secured. It frequently presents vulnerabilities such as user enumeration (confirming the existence of an email address), token leakage, or logical flaws that permit the resetting of another user's password.

The remainder of the page displays a conventional form, which requires an Email address (name="email"), rather than a standard username, and a password. For the sake of thoroughness, we will attempt default credentials, such as &lt;<admin@hammer.thm>&gt;:admin, despite the low probability of success. This attempt, in fact, proved unsuccessful.

**Targeted Directory Enumeration**

Given the leaked naming convention, it is now feasible to execute a highly targeted directory brute-force enumeration attack. For this purpose, we shall utilize ffuf and prepend the string "hrm\_" to every entry in the wordlist.

![](./images/im07.png)

The HTTP 301 status codes indicate that the resources are genuine directories on the server. Typically, Apache issues a 301 redirect to append a trailing slash to requests targeting directories:

- /hmr_css, /hmr_images, /hmr_js: These represent standard, innocuous web directories containing stylesheets, images, and client-side scripts. They rarely offer an initial point of compromise unless a configuration file is inadvertently exposed within them.
- /hmr_logs: Log files are frequently associated with the unintentional disclosure of sensitive information. They have the potential to reveal internal system paths, user email addresses, error messages, session tokens, or even credentials.

The next reconnaissance phase focuses on uncovering sensitive information by targeting the system logs directory at <http://hammer.thm:1337/hmr_logs/>. This directory contains a single, critical file: error.logs. Error logs are highly valuable for containing diagnostic details, path information, and potential exploitation clues. Therefore, the investigation will now concentrate on analyzing <http://hammer.thm:1337/hmr_logs/error.logs> to find vulnerabilities, misconfigurations, or data leaks that could lead to privilege escalation or system access.

![](./images/im08.png)

A close examination of the log entry "\[Mon Aug 19 12:02:34.876543 2024\] ... user <tester@hammer.thm>: authentication failure for "/restricted-area": Password Mismatch" reveals a highly probable valid email address: **<tester@hammer.thm>**. Given that the error explicitly states "Password Mismatch" rather than "User not found," there is a strong implication that this user account is active within the system's database.

Additionally, the log entry, specifically "\[Mon Aug 19 12:05:07.543210 2024\] ... client denied by server configuration: /home/hammerthm/test.php", discloses an internal file path. This strongly suggests the existence of a local system user named "hammerthm." Although this information may not be directly relevant to the web application at present, it represents a valuable potential target for subsequent SSH login attempts, should appropriate credentials (password or SSH key) be acquired.

**Investigating the Password Rest Mechanism**

The focus must now transition to the login interface, specifically to an examination of the password reset functionality, given that the underlying logic governing password resets is known to present significant security challenges. To expedite this procedure, we will employ Burp Suite.

![](./images/im09.png)

![](./images/im10.png)

![](./images/im11.png)

Analysis of the raw HTTP POST request revealed a significant logical flaw in the application's security implementation. Specifically, line 16 of the POST request demonstrates that while the application enforces a 180-second time limit, the remaining seconds (e.g., s=172) are passed as a client-side parameter to the server. This constitutes a classic Client-Side Trust vulnerability, where the server implicitly relies on the client (the browser) to accurately report the remaining time. By intercepting the request, an attacker can manipulate this parameter to effectively "freeze time". Continuously submitting the initial value, such as s=172, prevents the server from recognizing that the legitimate time limit has elapsed.

Furthermore, a 4-digit code comprises only 10,000 possible combinations (0000 through 9999). Typically, a time constraint mitigates the threat of exhaustive guessing. However, since the time limit can be successfully bypassed, the code is now easily susceptible to a brute-force attack.

However, analysis of the response side revealed the application's secondary defense mechanism: "Rate-Limit-Pending: 5". This signifies that the server actively monitors failed attempts. Only five further attempts are permissible before the server is likely to block the IP address, lock the account, or at minimum, reset the session, resulting in an HTTP 429 Too Many Requests error. A conventional Burp Intruder attack would therefore fail almost immediately.

At this juncture, two potential methods exist to bypass the reset mechanism:

- **Develop a Custom Exploit:** This involves constructing a tailored script to automate the password recovery brute-forcing process. The script would initially request a password reset and retrieve the PHPSESSID cookie. Subsequently, it would iteratively submit recovery codes in a brute-force manner, refreshing the PHPSESSID every five requests. Successful code submission is detected by observing a change in the word count of the response text. Upon completion, the script yields the valid recovery code, the PHPSESSID, and the response body. The subsequent action required is merely setting the PHPSESSID in the browser and reloading the page.
- **Burp Suite with IP Spoofing:** Web servers typically enforce rate limits by tracking the IP address of the incoming request. If the server can be induced to interpret each guess as originating from a distinct IP address, the rate limit will not be triggered.

**Step 2: Bypassing the password reset mechanism**

**Bypassing the password reset mechanism using IP spoofing**

Given the preference to avoid developing a custom script, the latter strategy has been selected. It is often possible to effectively spoof the requesting IP address by injecting specific HTTP headers utilized by proxies and load balancers to forward client IP information. The most prevalent header for this purpose is X-Forwarded-For.

To execute the attack, we have to configure Burp suite in the following way:

- Send the request "Enter Recovery Code" to the Intruder.
- In the positions tab, select the attack type to "Pitchfork" (which takes multiple payload lists and iterates through them simultaneously: Payload1-Item1 + Payload2-Item1, then Payload1-Item2 + Payload2-Item2, etc…).
- Add a new header right below Connection: keep-alive: X-Forwarded-For: 10.10.10.§1§
- Highlight the recovery code again and set the second payload marker: recovery_code=§0000§&s=172
- Go to the **Payloads** tab. We have two payload sets to configure:
  - Payload Set 1 (The IP Address):
    - Type: Numbers
    - From: 1
    - To: 10000
    - Step: 1
  - Payload Set 2 (The Recovery Code):
    - Type: Numbers
    - From: 0000
    - To: 9999
    - Step: 1
    - Min/Max integer digits: 4 (to ensure it generates 0001 instead of 1).

When we launch the attack, Burp Suite will send:

- Request 1: X-Forwarded-For: 10.10.10.1, Code: 0000
- Request 2: X-Forwarded-For: 10.10.10.2, Code: 0001
- ...and so on.

Sort the results by the **Length** column as they come in. Since we are bypassing the timer and the rate limit, we are just waiting for the one response that looks structurally different from the others.

![](./images/im12.png)

![](./images/im13.png)

This attempted attack was unsuccessful; however, it yielded new information: the initial assumption regarding the time limit was incorrect. Although the time limit can be manipulated on the client side, a secondary server-side validation is in place, as subsequent requests received the following response after the 180-second period elapsed:

![](./images/im14.png)

![](./images/im15.png)

At this point, utilizing ffuf could be an option, as it lacks the rate limiting present in Burp Suite Community Edition and thus could theoretically circumvent the lock within approximately 10-15 seconds. However, proper configuration can often be challenging in these scenarios. Consequently, the development of a custom script becomes necessary.

**Writing an exploit to bypass the password rest mechanism**

The proposed strategy for the custom script designed to automate the brute-force password recovery process is as follows:

- The script is intended to first initiate a password reset request and subsequently capture the PHPSESSID cookie.
- Following this, it would iteratively submit recovery codes in a brute-force manner, necessitating a refresh of the PHPSESSID after every five requests.
- Successful code submission is to be detected by observing a change in the word count of the server's response text. Upon successful completion, the script will yield the validated recovery code, the corresponding PHPSESSID, and the response body.

The subsequent required action is simply to set the determined PHPSESSID in the browser and reload the webpage.

However, a critical flaw exists within this strategy, specifically the requirement to refresh the PHPSESSID every five requests. Refreshing the PHPSESSID entails requesting a new password reset, which compels the server to generate a novel 4-digit recovery PIN. Implementing this step means the script is no longer brute-forcing a static code; instead, it is essentially guessing five numbers against a new, randomly generated PIN before repeating the process with yet another new PIN. Mathematically, this procedure transforms the script from a focused brute-forcing program into a process akin to a lottery, where success requires matching one of 10,000 possible PINs while simultaneously managing one of $ 65^{26} $ possible cookie values (considering that the number of possible cookies is determined by (number of options per character)^(length of the cookie), and the available options per character include all digits, all lowercase letters, all uppercase letters, and all "safe special characters").

However, as previously noted, the 5-request rate limit is only encountered when all requests originate from the same IP address.

Given these observations, the attack strategy can be refined by integrating the X-Forwarded-For bypass with the 180-second time constraint. This yields the following revised methodology:

- **Initialization:** The process begins with the script sending a single POST request to reset_password.php with the payload email=<tester@hammer.thm>.
- **Session Capture:** The script must extract the PHPSESSID cookie returned within the response headers. This captured session ID is to remain unchanged for the duration of the attack.
- **The Brute-Force Loop:** The script will iterate through all possible codes from 0000 to 9999. For each attempt, a POST request must be dispatched containing the following elements:  
   - recovery_code={guess}&s=172  
   - Cookie: PHPSESSID={captured_session}  
   - X-Forwarded-For: {random_ip}
- **Success Detection:** As correctly identified, a successful attempt will be flagged by detecting a change in the word count, the response length, or an HTTP 302 Redirect.

This approach supersedes the previous idea of session refreshing. Spoofing the IP address on every request circumvents the rate limit while ensuring the target PIN remains static.

A final, crucial consideration before the script's development concerns the execution speed. A conventional, synchronous for loop implemented in Python using the requests library is likely to achieve a throughput of only 5 to 10 requests per second. At this rate, attempting to guess 10,000 codes would require in excess of 15 minutes, thereby guaranteeing a failure against the 180-second server-side timer. Consequently, adherence to the 180-second threshold necessitates the concurrent submission of a substantial volume of requests. As such, the implementation must incorporate multithreading.

```Python
import requests
import concurrent.futures
import sys
import os

# Target information
TARGET_URL = "http://hammer.thm:1337/reset_password.php"
EMAIL = "tester@hammer.thm"

# Function to get the initial session cookie
def get_initial_session_cookie():
    # Starts the password reset mechanism and
    # grabs the single session cookie that is generated.
    print("[*] Initiating password reset for target...")

    session = None
    session_cookie_id = None

    # Use a Session object to automatically track cookies
    session = requests.Session()

    try:
        # Visit the page normally to initialize the PHP session
        session.get(TARGET_URL, timeout=5)

        # Submit the form to trigger the 4-digit code generation
        data = {"email": EMAIL}
        session.post(TARGET_URL, data=data, timeout=5)

        # Extract the cookie from the session object
        session_cookie_id = session.cookies.get("PHPSESSID")

        if session_cookie_id != None:
            print(f"[+] Got valid session: {session_cookie_id}")
            return session_cookie_id
    
    except requests.RequestException as e:
        print(f"[-] Error occurred: {e}")
        sys.exit(1)

    return None

# Function to attempt a single PIN guess
def send_pin(pin, session_cookie_id):
    # Send a single brute-force attempt to the server with the given PIN and session cookie.
    formatted_pin = f"{pin:04d}"

    # Spoof the IP address to bypass rate limiting
    headers = {
        "X-Forwarded-For": f"10.10.10.{pin}",
        "Content-Type": "application/x-www-form-urlencoded"
    }

    data = {
        "recovery_code": formatted_pin,
        "s": "172" # Client-side timer bypass
    }

    cookies = {
        "PHPSESSID": session_cookie_id
    }

    try:
        response = requests.post(TARGET_URL, headers=headers, data=data, cookies=cookies, timeout=5)

        # Check if the "Invalid" message is MISSING from the response
        if "Invalid or expired recovery code" not in response.text:
            print(f"[+] Found valid PIN: {formatted_pin}")
            return formatted_pin
        
        else:
            return False

    except requests.RequestException as e:
        print(f"[-] Error occurred: {e}")

    return None

def main():
    # 1. Get the single, static session ID
    session_cookie_id = get_initial_session_cookie()

    if session_cookie_id == None:
        print("[-] Failed to obtain session cookie. Exiting.")
        sys.exit(1)

    # 2. Brute-force the 4-digit PIN using concurrent threads
    print("[*] Starting brute-force attack on the 4-digit PIN...")

    with concurrent.futures.ThreadPoolExecutor(max_workers=100) as executor:
        futures = {executor.submit(send_pin, pin, session_cookie_id): pin for pin in range(10000)}

        for future in concurrent.futures.as_completed(futures):
            result = future.result()
            if result is not None and result is not False:
                print(f"\n[!!!] SUCCESS! Valid PIN found: {result}")
                print(f"[!!!] Session ID to use in browser: {session_cookie_id}")
                
                # Instantly terminates the process and kills all active threads
                os._exit(0)

    print("[-] Brute-force attack completed. No valid PIN found.")

if __name__ == "__main__":
    main()

```

Here is a detailed, section-by-section breakdown of the script's operation:

- **Imports and Setup:**
  - requests: The standard library utilized for executing HTTP requests in Python.
  - concurrent.futures: Provides the ThreadPoolExecutor, which enables the script to dispatch numerous requests simultaneously rather than awaiting the completion of each sequential request.
  - sys / os: Employed for managing script termination procedures.
- **Phase 1: Session Initialization (get_initial_session_cookie):**
  - This function is responsible for initiating the password reset process on the server and capturing the singular session token requisite for the subsequent phases of the attack.
  - **Rationale for a Session() object:** A direct requests.get() call discards cookies instantaneously. By leveraging requests.Session(), Python emulates a real web browser, automatically intercepting and retaining the PHPSESSID cookie transmitted by the server.
  - **Rationale for GET then POST:** Many PHP applications only issue a new session token upon the initial page load (GET). Once the session is established, the POST request submits the email and instructs the server to generate the 4-digit PIN associated with that specific session.
- **Phase 2: The Attack Payload (send_pin):**
  - This segment contains the core logical components of the exploit. It is designed to test a single PIN while actively circumventing the server's defense mechanisms.
  - **Zero-Padding:** The format string f"{pin:04d}" ensures that a number such as 7 is formatted as 0007. Without this measure, the application would reject the input for failing to meet the 4-digit length requirement.
  - **Bypass 1 (Rate Limiting):** The X-Forwarded-For header is utilized to deceive the backend into perceiving that each individual guess originates from a unique IP address (e.g., 10.10.10.1, 10.10.10.2). This action prevents the server from activating the "Too Many Requests" block after a minimal number of attempts.
  - **Bypass 2 (Client-Side Timer):** The s=172 parameter is employed to freeze the client-side timer, transmitting a static value to the server to prevent request rejection based on the browser's perceived clock.
  - **Negative Assertion:** Instead of searching for an explicit "Success" message, the script evaluates for the _absence_ of the predetermined error message. This constitutes a highly reliable scraping technique, as the success page's exact appearance may be unknown, but the failure page's characteristics are precisely defined.
- **Phase 3: The Multithreaded Engine (main):**
  - This section manages the high operational speed necessary to overcome the 180-second server-side timer constraint.
  - **The Thread Pool:** By configuring 100 workers, Python initiates 100 separate threads that concurrently execute the send_pin function. This parallelism converts an operation that would otherwise require 15 minutes into an approximately 10-second attack, comfortably defeating the 3-minute server timeout.
  - **Dictionary Comprehension:** This construct efficiently creates a queue of 10,000 tasks (corresponding to testing PINs 0000 through 9999) and feeds them to the worker pool at the maximum possible network throughput.
  - **as_completed:** Rather than mandating that guess 0000 conclude before checking guess 0001, this iterator yields results the exact millisecond any thread successfully finishes its task.
  - **The Kill Switch (os.\_exit(0)):** Should the script identify the correct PIN (e.g., at guess 1234), thousands of threads may still be active or queued in the background. A standard sys.exit() would await their completion (causing the terminal to hang). os.\_exit(0) interacts directly with the operating system to forcefully and instantaneously terminate the Python process.

Circumventing the login functionality and acquiring the first flag

The initial step is to execute the script.

![](./images/im16.png)

The following procedure details the exact steps required to exploit this session and circumvent the reset mechanism:

- Navigate to <http://hammer.thm:1337/reset_password.php>.
- Initiate the password reset function using the email address <tester@hammer.thm>.
- Access the browser's Developer Tools.
- Proceed to the Storage tab (in Firefox) or the Application tab (in Chrome/Edge).
- Expand the Cookies section located on the left-hand panel and select the appropriate website URL.
- Locate the PHPSESSID cookie and double-click its Value field.
- Paste the valid session cookie.
- Input the identified code.
- Submit the code for processing.

Please note: Upon the completion of Step 2, the remaining steps must be executed within a timeframe not exceeding 180 seconds.

Following the successful completion of Step 9, it becomes possible to reset the password of the targeted account to a password of one's choosing (e.g., test1).

Subsequently, access to the site was successfully obtained utilizing the designated email address and the recently reset password, specifically <tester@hammer.thm> and test1, respectively. Following a successful login, the user is redirected to the page <http://hammer.thm:1337/dashboard.php>. On this page, the first flag and a field that permits command execution on the server are identified.

![](./images/im17.png)

![](./images/im18.png)

![](./images/im19.png)

![](./images/im20.png)

**Step 3: Getting the content of the file /home/ubuntu/flag.txt**

As we previously did with the landing page, it is necessary to analyze the source code of the dashboard page.

![](./images/im21.png)

The source code contains two script sections.

The second and most crucial section is examined first. This section contains a significant vulnerability embedded within the JavaScript. Analysis of this &lt;script&gt; tag reveals that the application captures the command entered in the form, packages it, and transmits it to execute_command.php. To authenticate the user's identity, a hardcoded **JSON Web Token (JWT)** is attached within the Authorization header.

Decoding the hardcoded JWT using [jwt.io](http://jwt.io) reveals the precise privileges assigned by the server to the user tester@hammer:

![](./images/im22.png)

Currently, the user's assigned role is restricted to "user". Attempting to execute privileged commands will likely result in rejection by the backend system. It is therefore necessary to escalate this role to "admin". Typically, modifying the payload of a JSON Web Token (JWT) is infeasible as it invalidates the cryptographic signature. However, a critical vulnerability exists within the Header.

Consider the kid (Key ID) parameter in the header: "\\/var\\/www\\/mykey.key". The kid parameter is intended to be a simple string identifier referencing a key within a database. In this instance, the developer is explicitly passing a local file path. This configuration implies that the backend server retrieves the value of kid, opens the corresponding file on the Linux filesystem, reads its contents, and utilizes this content as the secret key for signature verification. This design introduces the potential for a Directory Traversal attack. Specifically, by altering the kid parameter to reference a file whose contents are **pre-existing knowledge**, an attacker can forge and sign custom JWTs.

The initial segment of the application incorporates a classic client-side security control that initiates a logout every 1000 milliseconds. A detailed analysis of this script reveals the mechanism of the forced logout:

- getCookie('persistentSession'): This function queries the browser's local cookie storage specifically for a cookie named persistentSession.
- checkTrailUserCookie(): This function evaluates the result. Should trailUser be null or empty (indicating the cookie's absence), it executes window.location.href = 'logout.php', which immediately redirects the browser to the logout page.
- setInterval(..., 1000): This serves as the execution trigger, instructing the browser to perform the aforementioned check every 1000 milliseconds (one second).

During the prior password reset bypass, only the PHPSESSID cookie was injected into the browser. The persistentSession cookie was not present. Consequently, upon loading the Dashboard, the server initially accepted the PHPSESSID and delivered the page's HTML. Precisely one second later, however, the browser executed this JavaScript, detected the absence of the persistentSession cookie, and initiated the forced logout.

Nevertheless, as this is a **client-side** validation (executed within the browser, not on the server), it is readily circumvented. By utilizing the Burp Suite proxy to intercept the POST request containing the commands sent to the server and forwarding it to the Repeater tool, direct interfacing with the API is possible, thereby bypassing the automatic logout mechanism.

![](./images/im23.png)

![](./images/im24.png)

The subsequent step involves identifying the executable commands on the server. To accomplish this, we will utilize ffuf in conjunction with a [custom TXT file](./linux_commands_fuzz_list.txt) containing 102 common Linux commands. These commands encompass a range of functionalities, including fundamental reconnaissance (whoami, id, pwd), file manipulation (cat, tac, head), networking capabilities (curl, nc, ping), and potential reverse shell execution mechanisms (python, bash, perl).

The ffuf command employed is as follows:

```bash
ffuf -w linux_commands_fuzz_list.txt:FUZZ \
     -u http://hammer.thm:1337/execute_command.php \
     -X POST \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer YOUR_JWT_TOKEN_HERE" \
     -b "PHPSESSID=YOUR_PHPSESSID_HERE; persistentSession=no" \
     -d '{"command": "FUZZ"}' \
     -fr "Command not allowed"  \
     -t 50
```

![](./images/im25.png)

As illustrated in the image, the sole executable command is "ls". Consequently, we will proceed to execute this command within the Burp Suite Repeater.

![](./images/im26.png)

The critical file within the output is 188ade1.key, which may potentially serve as a key file enabling the signing of custom JSON Web Tokens (JWTs), possibly with elevated privileges. Therefore, the immediate course of action is to access and analyze the contents of this file.

![](./images/im27.png)

This string is precisely 32 characters in length and is composed exclusively of numerical digits (0-9) and the lowercase letters 'a' through 'f'. Such strings are commonly identified as MD5 hashes; this supposition can be verified using the resource available at <https://hashes.com/en/tools/hash_identifier>.

![](./images/im28.png)

In this specific context, this MD5 hash could represent one of three possibilities:

- **A Password Hash:** It may correspond to the hashed password for the system user hammer.thm or the tester web account.
- **An API Token/Secret:** It might serve as a backend secret for another service residing on the server.
- **A JWT Signature:** It could potentially be a file utilized to sign JSON Web Tokens (JWT) with elevated privileges.

Based on an informed hypothesis, we are inclined to favor the third option. Consequently, we will proceed to forge a JWT token using [jwt.io](http://jwt.io), implementing the following modifications:

- The kid parameter will be altered to /var/www/html/188ade1.key to instruct the server to locate the key within that specified file path.
- The exp (expiration time) will be changed to 2778372380 to secure ample time for subsequent testing. This modification is essential because retaining the original expiration time (exp) could result in the server rejecting the fabricated token with a 401 Unauthorized: Expired token error, as the original token's validity period would have already elapsed.
- The role claim will be modified to "admin" in an attempt to acquire higher privileges.
- The secret will be set to 56058354efb3daa97ebab00fabd7a7d7.

![](./images/im29.png)

To determine the validity of the forged token, we will reiterate the previous ffuf test, substituting the existing token with the newly generated one (specifically modifying the "Authorization: Bearer" header while retaining the current PHPSESSID).

![](./images/im30.png)

![](./images/im31.png)

As demonstrated, the forged JWT is functional with admin privileges; therefore, we can proceed to retrieve the flag located at **/home/ubuntu/flag.txt** by utilizing the Burp Suite Repeater (it is essential to replace "Authorization: Bearer" and "token" headers with the forged token, consistent with the approach used in ffuf):

![](./images/im32.png)

We have successfully located the final flag.

**Key takeaways and comparison to real-world scenarios**

The Hammer room highlights several critical security anti-patterns and vulnerabilities that are frequently exploited in real-world web applications.

| Vulnerability Type | Description | Remediation/Mitigation |
| ------ | ----- | ------- |
| Client-Side Trust | Relying on the client (browser) to enforce security measures, such as time limits (s=172 parameter), allows attackers to easily bypass controls by manipulating client data. | Always enforce business logic and critical security checks exclusively on the server side. Never trust client-provided input for security-critical decisions. | 
| Lack of Rate Limiting | Failure to properly implement rate limiting, combined with an exploitable X-Forwarded-For header, allows for resource-intensive attacks like brute-forcing. | Implement robust, server-side rate limiting based on a combination of factors (IP, session, user ID). Disallow or strictly validate proxy-related headers like X-Forwarded-For in security-critical flows. |
| Insecure Error Handling/Logging | Exposing detailed error logs (error.logs) that contain sensitive information like valid user email addresses (tester@hammer.thm) and internal file paths (/home/hammerthm/test.php). | Implement structured, secure logging. Logs should be stored on a protected, internal system and should never be publicly accessible. Sanitization must ensure no sensitive data is included in logs. |
| Insecure JWT Implementation (Kid Parameter)| Using a dynamic, user-controllable parameter like kid (Key ID) in the JWT header as a file path for key retrieval creates a critical Directory Traversal vulnerability. | The kid parameter should only reference a non-path identifier (e.g., a UUID or simple key name) from a trusted, pre-configured list of keys. Never allow user input to dictate file paths or execute file system operations. |
| Client-Side Security Controls | Implementing security checks, like forced logout (checkTrailUserCookie), solely in JavaScript on the client side. Attackers can trivially bypass these by intercepting API calls or disabling JavaScript. | All authentication and authorization decisions must be made and enforced on the backend server. Client-side controls can only ever provide a better user experience, not security.
Weak Brute-Force Resilience | Using a short, 4-digit PIN for password recovery without adequate time limits or rate-limit enforcement. | Use long, complex, and high-entropy recovery tokens (e.g., 32-character base64 strings). Implement exponential backoff for failed attempts and block accounts/IPs after a few tries. |

**Methodology and Operational Security considerations**

The combination of vulnerabilities found in this room, starting with poor reconnaissance controls and escalating through a logic flaw to gain administrative access, is highly reflective of complex attacks seen in the wild. The JWT vulnerability, in particular, mirrors high-severity flaws that have been discovered in widely used authentication libraries, demonstrating how a single, flawed design decision can lead to complete compromise.

The necessity of writing a custom, multithreaded script to bypass the time limit also illustrates how modern penetration testing requires code development skills to defeat complex server-side timing and rate-limit constraints.

While the multithreaded brute-force approach successfully defeated the 180-second server-side timer by sending approximately 10,000 requests in under 10 seconds, it is crucial to recognize the operational security implications of this methodology in a real-world scenario.

This high volume, high-speed burst of traffic (a "smash-and-grab" technique) would generate significant network "noise". In a live production environment, this activity would almost certainly:

- **Trigger a Web Application Firewall (WAF):** Most WAFs are configured to detect and block IP addresses exhibiting a sudden spike in requests (rate exceeding 100 requests per second is a common threshold).
- **Alert a Security Operations Center (SOC):** Security monitoring tools (e.g., SIEMs) would flag the rapid, sequential access of a password reset endpoint originating from a single IP (even with the X-Forwarded-For header) as a highly suspicious brute-force event, leading to immediate investigation and possible IP ban.

In conclusion, this technique is highly effective for controlled capture-the-flag (CTF) environments where detection is not a factor. In a real-world penetration test, a more stealthy, lower-and-slower approach, perhaps distributing the requests over hours or routing them through rotating proxy chains, would be necessary to avoid immediate detection and mitigation.
