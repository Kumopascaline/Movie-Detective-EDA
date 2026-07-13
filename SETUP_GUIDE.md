# 🛠️ Setup Guide — Before Class
### Movie Data Detective: Python + Jupyter in VS Code

**Send this to interns the day before class.** Ask everyone to complete it and arrive ready — don't burn class time on installs.

---

## Step 1: Install Python

1. Go to **https://python.org/downloads**
2. Download the latest version (3.11 or higher)
3. **Windows users:** On the first install screen, check ✅ **"Add Python to PATH"** before clicking Install — this is the #1 setup mistake.
4. **Mac users:** Run the installer as normal.

**Verify it worked** — open a terminal (Mac: Terminal app, Windows: Command Prompt) and type:
```
python --version
```
You should see something like `Python 3.12.1`. If you see an error, restart your computer and try again.

---

## Step 2: Install VS Code

1. Go to **https://code.visualstudio.com**
2. Download and install for your operating system
3. Open VS Code once to confirm it launches

---

## Step 3: Install VS Code Extensions

Inside VS Code:
1. Click the **Extensions** icon on the left sidebar (looks like 4 squares)
2. Search for **"Python"** (by Microsoft) → click **Install**
3. Search for **"Jupyter"** (by Microsoft) → click **Install**

---

## Step 4: Install Python Libraries

Open a terminal inside VS Code: **Terminal menu → New Terminal**

Copy and paste this line, then press Enter:
```
pip install pandas matplotlib seaborn jupyter
```

Wait for it to finish (1-3 minutes). You'll see a lot of text scroll — that's normal.

---

## Step 5: Test Everything Works

1. Create a new folder on your Desktop called `datascience-class`
2. Open that folder in VS Code: **File → Open Folder**
3. Create a new file called `test.ipynb` (File → New File, name it exactly that)
4. VS Code will open it as a notebook. Click **"Select Kernel"** in the top right → choose the **Python** option that appears
5. Click into the first cell, type:
   ```python
   print("Ready for class!")
   ```
6. Press **Shift + Enter** to run it

✅ **If you see "Ready for class!" printed below the cell — you're all set!**
❌ **If you get an error, take a screenshot and send it to the instructor before class.**

---

## What to Bring to Class
- Laptop, fully charged + charger
- This setup completed and tested
- Curiosity! No prior coding experience needed 🎉
