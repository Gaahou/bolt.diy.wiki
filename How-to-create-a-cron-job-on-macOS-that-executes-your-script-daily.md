To create a cron job on macOS that executes your script daily, follow these steps:

---

### **Step 1: Save the Script**
1. Open a terminal and create a new file for your script:
   ```bash
   nano ~/update-repo.sh
   ```
2. Paste the script into the file:
   ```bash
   #!/bin/bash
   cd /path/to/local/repo
   git fetch upstream
   git checkout main
   git merge upstream/main
   git push origin main
   ```
3. Make the script executable:
   ```bash
   chmod +x ~/update-repo.sh
   ```

---

### **Step 2: Edit the Cron Job**
1. Open the cron editor:
   ```bash
   crontab -e
   ```
   If prompted, select your preferred editor (e.g., `nano`).

2. Add the following line to schedule the script to run daily at 2:00 AM:
   ```bash
   0 2 * * * /bin/bash ~/update-repo.sh >> ~/update-repo.log 2>&1
   ```
   - `0 2 * * *`: Specifies the job to run daily at 2:00 AM.
   - `>> ~/update-repo.log 2>&1`: Redirects output and errors to a log file for troubleshooting.

3. Save and close the editor (in `nano`, press `CTRL+O`, `Enter`, then `CTRL+X`).

---

### **Step 3: Verify the Cron Job**
1. List your current cron jobs to ensure it's added:
   ```bash
   crontab -l
   ```

2. Ensure your script runs without issues:
   - Run it manually first to confirm:
     ```bash
     /bin/bash ~/update-repo.sh
     ```

---

### **Optional: Debugging**
- If the cron job doesn't seem to run, check the log file (`~/update-repo.log`) for output and errors.
- If needed, check the system's cron logs:
   ```bash
   grep CRON /var/log/system.log
   ```

You're all set! Let me know if you need further assistance.