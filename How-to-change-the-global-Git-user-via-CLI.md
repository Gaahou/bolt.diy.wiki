To change the global Git user in the terminal, you can follow these steps:

---

### **Step 1: Check Current Global User Configuration**
To see the current Git global user configuration:
```bash
git config --global user.name
git config --global user.email
```

---

### **Step 2: Set New Global User**
Set a new global username:
```bash
git config --global user.name "Your New Name"
```

Set a new global email:
```bash
git config --global user.email "yournewemail@example.com"
```

---

### **Step 3: Verify the Changes**
Verify that the changes have been applied:
```bash
git config --global --list
```
You should see the updated `user.name` and `user.email` values in the output.

---

### **Optional: Set User for a Specific Repository**
If you only want to change the Git user for a specific repository (and not globally), navigate to the repository's directory and use:
```bash
git config user.name "Your Repo-Specific Name"
git config user.email "yourrepo-specific@example.com"
```

To confirm the settings for the repository:
```bash
git config --list
```

---

### **Step 4: Edit the Global Config File (Optional)**
If you prefer to edit the configuration directly:
1. Open the global Git configuration file:
   ```bash
   nano ~/.gitconfig  # Use your preferred editor
   ```
2. Update the `[user]` section:
   ```ini
   [user]
       name = Your New Name
       email = yournewemail@example.com
   ```
3. Save and close the file.

---

These changes will apply to all new commits globally unless overridden by repository-specific settings. Let me know if you need further assistance!

---

### Howto: Remove the **Git credentials cache from OSX Keychain**

---

For Windows
click on window button > credential manager > Windows credentials > Generic credentials

Next, remove or edit the Github keys.

For Mac 🍎
1-In Finder, search for the Keychain Access app.

2In Keychain Access, search for github.com.

3-Find the "internet password" entry for github.com.

4-Edit or delete the entry accordingly.

[Share](https://stackoverflow.com/a/68903010)

---

### Howto: Fix the **remote: Support for password authentication was removed on August 13, 2021.**

---

[Reference](https://dev.to/shafia/support-for-password-authentication-was-removed-please-use-a-personal-access-token-instead-4nbk)