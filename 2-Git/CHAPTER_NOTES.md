# Chapter 2: Time Travel for Coders (Git)

**Hello again!** 👋

In this chapter, we take a detour from math to learn the **single most important tool** for any developer: **Git**.

Think of Git as a **time machine** for your code. It allows you to save checkpoints (like in a video game) so if you mess up, you can go back to a version where everything worked.

---

## 1. The Core Concepts

### Version Control
Imagine writing an essay and saving files like `final.doc`, `final_v2.doc`, `final_REAL_v3.doc`. That's messy. Git handles this elegantly. It tracks every change you make to every file, who made it, and when.

### The Repository (Repo)
This is just a fancy name for the project folder that Git is watching. It's your project's home.

---

## 2. The Golden Workflow

You will do this loop thousands of times in your career. Memorize it!

### 1. `git add` (The Stage)
This is like putting items in your shopping cart. You are telling Git, "I want to include these changes in my next checkpoint."
*   `git add index.html` (Adds a specific file)
*   `git add .` (Adds **everything** that changed. Dangerous but convenient!)

### 2. `git commit` (The Save Button)
This actually creates the checkpoint. You MUST attach a message explaining *what* you did.
*   `git commit -m "Added a hello world HTML file"`
*   **Pro Tip:** Write meaningful messages. "Fixed bug" is bad. "Fixed typo in header tag" is good.

### 3. `git push` (Upload)
This sends your saved checkpoints from your laptop to the cloud (GitHub). Now your code is safe, and others can see it.
*   `git push origin main`

---

## 3. Collaboration

### `git pull` (Download)
If you are working with a friend (or Thomas!), and they push code to GitHub, you need to `pull` it down to your computer to see it.

### Branches (Parallel Universes)
Git lets you create a separate timeline called a **branch**. You can break things on your branch without affecting the main code. Once your feature works, you **merge** it back into the main timeline.

---

### **Key Takeaway**
*   **Add** = Prepare the changes.
*   **Commit** = Save the changes.
*   **Push** = Share the changes.

Mastering these three commands puts you ahead of 90% of beginners. Onwards to the math! ➡️
