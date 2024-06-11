# FUZZING

### ABOUT

- FUZZING

  - Fuzzing is t a Testing Technique.
  - Used to Discover Vulnerabilities, bugs in the Application, Services, OS.
  - Inputting large amount of Random data (FUZZ) to the Target System.
  - Observing how the target system behaves with unexpected / invalid inputs to identify potential security weaknesses.

### ASPECTS

- KEY ASPECTS

  - Automated testing
  - Random Data
  - Target Device
  - Crash Detection
  - Coverage-based Fuzzing
  - Feedback Mechanisms

### TOOLS

- FUZZING TOOLS

  - AFL (American Fuzzy Lop)
  - Google's OSS-Fuzz
  - HonggFuzz
  - AndroFuzz
  - CDF (Crypto Differential Fuzzing)
  - Cluster Fuzzing
  - FuzzBench

## CDF

- ABOUT

  - Crypto Differential Fuzzing
  - Tool that automatically test the correctness and security of the Cryptographic Software.
  - CDF can detect implementation errors, compliance failures, side-channel leaks etc.
  - Focused on **Crypto Libraries**
  - Coded in Go Language
  - Interfaces : **DSA, ECDSA, ENC, RSAENC, RSA, XOF** etc.
  - Process : `./cdf rsaenc examples/oaep_rsa2048_go examples/oaep_rsa2048_cryptopp`

    - Implementing 2 programs for the process to happen
    - One Language for Encryption 
    - Another Language for Decryption

      > `rsaenc` - Interface used
      >
      > `examples/oaep_rsa2048_go` - For Encryption (Language : GO)
      >
      > `examples/oaep_rsa2048_cryptopp` - For Decryption (Language : PYTHON)

   - Input Manipulation is called as **FUZZING**

### DOWNLOAD

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/2946d655-2f5e-4b3b-a05c-64f5a26c328e)

  > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/2c871516-de4e-4aa8-b570-a43254588e7a)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/85060800-b87b-4dae-afd8-9b262c4e0bd9)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/0fdc3ecd-724b-4b32-a0aa-dbbb1165c8fe)

> BUILDING `GO` 
>
>  - COMMAND : `mingw32-make`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/4aa2747e-16f6-4bdf-b2e0-2fb11deac72b)

- Examples Folder
 
  > Contains all the available Languages for Encryption and Decryption

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/c370ede2-204e-4816-a4f5-fc0d629269cd)
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/08ff51f4-570d-4ae9-9a9f-66355b6d142c)

- `./cdf rsaenc examples/oaep_rsa2048_go examples/oaep_rsa2048_cryptopp`

  > `rsaenc` - Interface used
  >
  > `examples/oaep_rsa2048_go` - For Encryption (Language : GO)
  >
  > `examples/oaep_rsa2048_cryptopp` - For Decryption (Language : PYTHON)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/298ca1f8-0cf7-4d3a-9555-a849001bb809)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/18606e8b-5bc9-46e7-86c4-44e7bc9493d3)

![image](https://github.com/NANDITHA90/Android-Security/assets/85455463/2cca19b3-cfa5-4856-82bf-7bd8cfe731e9)

> The Output will be running in the NOTEPAD


***
























































