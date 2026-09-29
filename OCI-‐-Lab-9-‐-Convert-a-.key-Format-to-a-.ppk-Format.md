# **Reason to Convert**

When we download a private SSH key, it gets downloaded in the .key (PEM) format, but for authentication to login to our instance using PuTTY, we need the private key in the .ppk (PuTTY Private Key) format. To change the private key format to use with PuTTY, we need PuTTYgen, which is the PuTTY Key Generator application.

## **Steps to Convert**

### **Step 1** - Download PuTTY Package file
**Note:** [PuTTY Package file](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) comes with bundle of applications which includes PuTTYgen (for key generation), PuTTY (for connecting to the instance) and other utility applications.