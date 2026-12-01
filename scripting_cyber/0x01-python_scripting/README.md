# Python for Cybersecurity

# Introduction

This quiz-based module explores how Python is used in cybersecurity for automation, vulnerability scanning, malware analysis, and building security tools. You’ll learn key Python libraries, scripting concepts, and how to interpret security-related code.

## Why It Matters: 

Python is the top language in cybersecurity. Understanding it lets you automate tasks, analyze scripts, and use or build security tools effectively skills required for many cybersecurity roles.

## Resources

### Read or watch:

Read The Concept Page

[Python for Cybersecurity](https://academy.dlh.lu/rltoken/wZLZFtwEugCEt_uuRYQ_IA) 

#### Python Fundamentals

- [Python Official Tutorial](https://academy.dlh.lu/rltoken/OgBgyIZxPvw-9NbPlYS7pw) 
- [Python Standard Library](https://academy.dlh.lu/rltoken/5V5-en_m80rmOaZqWXj6mg) 
- [PEP 8 Style Guide](https://academy.dlh.lu/rltoken/7NykGDrlFLTKz3GIbv-Plw)

#### File I/O in Python

- [Python File Handling](https://academy.dlh.lu/rltoken/0MmSlNVRJXPH0dg9mkQT6A)
- [Context Managers and with Statement](https://academy.dlh.lu/rltoken/A6vs1wA1hPxayF4xTofguA)


#### Python Libraries

**socket Module**

- [Python socket Documentation](https://academy.dlh.lu/rltoken/IzHpzI4DL0e8Tm-LkdFhSA)
- [Socket Programming in Python](https://academy.dlh.lu/rltoken/2u6DmLgzjJP_ByX8ApgTnQ)
- [Socket Programming HOWTO](https://academy.dlh.lu/rltoken/58KMv3M0QauIy8LacSUxzQ) 


**dnspython Library**

- [dnspython Documentation](https://academy.dlh.lu/rltoken/qdg8PIO4DCIcNYU2RICXvA)
- [dnspython GitHub](https://academy.dlh.lu/rltoken/nDPCMTpCJHEf1D5XgMybUw)

**requests Library**

- [Requests Official Docs](https://academy.dlh.lu/rltoken/1H2f0DP8Djzr9zVD49kMXQ)
- [Requests Quickstart](https://academy.dlh.lu/rltoken/9zJtWvaocwjdUZtN97aYMw)
- [Real Python - Python's Requests Library](https://academy.dlh.lu/rltoken/6V_Ta9gm_iRLQUzMTV35XQ)
- [Making HTTP Requests with Python](https://academy.dlh.lu/rltoken/aIfvFlwd2a_BQf3hzisyTw)

**BeautifulSoup Library**

- [BeautifulSoup Documentation](https://academy.dlh.lu/rltoken/N7OgDYx7sYZEzRlml-JBAg)
- [BeautifulSoup Tutorial](https://academy.dlh.lu/rltoken/gfcVqCPy_JREPvZQkYLdyQ)


#### Python for Cybersecurity

- [Python for Cybersecurity](https://academy.dlh.lu/rltoken/VZBjrHrUmkcf6GIDjBMDBA)

- [Python for Cybersecurity: How to Protect Your Business from Threats](https://academy.dlh.lu/rltoken/ICpQvz8FpuUZrhrhJx3p7g)


#### Reference Materials

**Cheat Sheets**

- [Python Cheat Sheet](https://academy.dlh.lu/rltoken/h_asyThQ9d4hUyavuW7V0g)
- [HTTP Status Codes Cheat Sheet](https://academy.dlh.lu/rltoken/0i_S6DR9HAWkKxIuuguHlg)


## Learning Objectives

At the end of this project, you are expected to be able to  [explain to anyone](https://academy.dlh.lu/rltoken/6wZ6KBh8VI8RXkv-Y-asMg),  **without the help of Google**:

* What is the correct way to write a Python script with proper syntax?
* What are variables, data types, and operators used for in Python?
* What conditions would you use to implement `if`, `elif`, and `else` statements?
* What is the difference between a `for` loop and a `while` loop, and when do you use each?
* What is a function in Python, and how do you define and call it with parameters and return values?
* What is the `socket` module used for, and how do you import and use it in a script?
* What are Python's built-in functions like `input()`, `print()`, `len()`, and `open()` used for?
* What do string methods such as `.strip()`, `.split()`, and `.format()` allow you to do?
* What operations can you perform on Python lists?
* What command do you use to install Python packages using `pip`?
* What steps are needed to import and use external modules such as `dnspython`, `requests`, or `beautifulsoup4`?
* What should you look for when reading and understanding Python library documentation?
* What is the proper way to use third-party APIs effectively in a Python script?
* What methods can you use to read text files using `open()` and context managers?
* What are the correct techniques to write data to files in Python?
* What is the right way to parse file content line by line?
* What are the file modes (`'r'`, `'w'`, `'a'`), and what is each one used for?
* How do you resolve a domain to an IP address in Python?
* What is `socket.gethostbyname()` used for?
* What library do you use for advanced DNS queries?
* How do you make an HTTP GET request in Python?
* What library do you use for HTTP requests in Python?
* How do you access response headers in Python?
* How do you check if a port is open in Python?
* What does `socket.connect_ex()` return for an open port?
* What library is used to parse HTML in Python?
* What is `BeautifulSoup` used for?
* What does `.prettify()` do?
* What is web scraping?
* What is web crawling?
* What is recursion and how is it used in web crawling?


## Requirements

### General

* Install `Python 3.8+` required
* Allowed editors: `vi`, `vim`, `emacs`
* All your scripts will be tested on `Kali Linux`
* All your files must be `executable`
* All your files should end with a new line ([Why?](https://academy.dlh.lu/rltoken/Y380S4oC5fM7_LsC6g0N6Q))
* The first line of all your files should be exactly `#!/usr/bin/env python3`
* Your code should use the `pycodestyle` style
* Your code should not be executed when imported (by using `if __name__ == "__main__":`)
* Using Virtual Environment is the best practice
* A `README.md` file, at the root of the folder of the project, is mandatory

**Required Libraries**

Install the following Python libraries:

			* scapy>=2.5.0
			
			* dnspython>=2.4.0
			
			* requests>=2.31.0

			* beautifulsoup4>=4.12.0
			
			* python-whois>=0.8.0
			
			* shodan>=1.31.0
			
			* colorama>=0.4.6
			
		

**Remember**: 

The goal is not just to complete the tasks, but to **understand** the concepts deeply enough to explain them to others and apply them in new situations.
