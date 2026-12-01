# Buffer overflow

<img src="https://pbs.twimg.com/media/EiIqZPbX0AA63KT?format=jpg&name=small" style="width: min(400px, 65%);"/>


### Context

**Scenario**: You are an Incident Responder investigating a compromised server. A critical service is running that contains a hardcoded malicious string like a command-and-control IP address. You cannot stop the service because it would alert the attacker, but you must neutralize the threat immediately. Your mission is to surgically remove the malicious string from the process's memory while it continues to run.

**The Goal**: To manipulate memory, you must first understand its layout. While the resources cover how **Buffer Overflows** accidentally corrupt memory, this task requires you to control it precisely. You will write a script to locate the Heap segment of a running process and modify specific data inside it. This proves your understanding of Linux process memory structure, a prerequisite for advanced exploitation techniques.

### Resources

#### Read or watch:

-	 [What is buffer overflow](https://academy.dlh.lu/rltoken/NczkQKz0IebdFkx-LmSCEw)
-	 [What Is a Buffer Overflow Attack](https://academy.dlh.lu/rltoken/ZDnvNv2vH8ogyJcThrUUPw)
-	 [buffer overflow attack types and prevention methods](https://academy.dlh.lu/rltoken/8MA4rYQXJs7GJDpC5HHVVQ)
-    [How Buffer Overflow Attacks Work](https://academy.dlh.lu/rltoken/vmmQeXGeupBLJ44zMSKdrw)
-    [Buffer Overflow in Cyber Security - What is, Types, & Consequences](https://academy.dlh.lu/rltoken/cSWx090kiSXu_ZH4ULlOXQ)
-    [Overflow Vulnerabilities](https://academy.dlh.lu/rltoken/2_DJIKLTTW_HXexwr04OGw)
-    [Consequences of Buffer Overflow](https://academy.dlh.lu/rltoken/lMFpFYWBqvgRfZW8uiYmeg)
-    [Mitigation Strategies](https://academy.dlh.lu/rltoken/1aKx_0hKocpDIuw_w0A2gw)
-    [Common C Code Vulnerabilities and Mitigations  relate to buffer overflows](https://academy.dlh.lu/rltoken/TjGzcat4on7uaXek1cw7Ow)

#### References:

-    [Buffer Overflow](https://academy.dlh.lu/rltoken/ky48WX1OqqQV3peAORDbLg)
-    [The /proc filesystem](https://www.kernel.org/doc/Documentation/filesystems/proc.txt) 

### Learning Objectives

At the end of this project, you are expected to be able to [explain to anyone](https://academy.dlh.lu/rltoken/jkDOewhFGLhBaQ8J_CrVIw), **without the help of Google**:

-	 What is a buffer?
-    What is Buffer Overflow?
-	 What is a Buffer Overflow Attack?
-    What causes buffer overflow attacks?
-	 How do Attackers Orchestrate Buffer Overflow Attacks?
-	 What are the different types of buffer overflow attacks?
-    How to detect buffer overflow?
-    What are the consequences of Buffer Overflow?
-	 How To Prevent and Mitigate Buffer Overflow Attacks?


### Requirements 

#### Python Scripts

- Allowed editors: `vi`, `vim`, `emacs`
- All your files will be interpreted/compiled on Ubuntu 14.04 LTS using `python3` (version 3.4.3)
- All your files should end with a new line
- The first line of all your files should be exactly `#!/usr/bin/python3`
- A `README.md` file, at the root of the folder of the project, is mandatory
- Your code should use the `PEP 8` style
- All your files must be executable
- The length of your files will be tested using `wc`

#### Python Test Cases

- Allowed editors: `vi`, `vim`, `emacs`
- All your files should end with a new line
- All your modules should have a documentation (`python3 -c 'print(__import__("my_module").__doc__)' `)
- All your classes should have a documentation (`python3 -c 'print(__import__("my_module").MyClass.__doc__)' `)
- All your functions (inside and outside a class) should have a documentation (`python3 -c 'print(__import__("my_module").my_function.__doc__)' ` and `python3 -c 'print(__import__("my_module").MyClass.my_function.__doc__)' `)
- We strongly encourage you to work together on test cases, so that you don't miss any edge case
