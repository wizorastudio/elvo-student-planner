# **🎓 Elvo Student Planner**

A modern, browser-based personal productivity tool designed for students. Inspired by the clean aesthetics of Notion and HeyElvo, this planner runs entirely in your browser with **no installation** and **no server** required.

## **✨ Key Features**

* **📊 Command Dashboard:** A central hub showing daily stats, upcoming deadlines, and live timer status.  
* **📋 Kanban Assignments:** A Trello-style board to manage tasks through "To Do", "Doing", and "Done" stages.  
* **📚 Course Manager:** organize subjects with color codes (e.g., Math is Blue, History is Yellow).  
* **🍅 Focus Timer:** Built-in Pomodoro timer with three modes: Focus (25m), Short Break (5m), and Long Break (15m).  
* **🌙 Dark/Light Mode:** Instant theme switching that persists for the session.  
* **🔒 100% Private:** Your data never leaves your computer. It is stored in temporary browser memory and saved via local files.

## **🚀 Quick Start**

1. **Download:** Save the planner.html file to your computer.  
2. **Open:** Double-click the file to open it in Chrome, Firefox, Safari, or Edge.  
3. **Use:** Start adding tasks immediately\!

## **💾 How to Save Your Data (Important\!)**

Because this app is designed to be ultra-secure and serverless, it does not store data in a cloud database. **If you close the tab, unsaved data will be lost.**

### **To Save Progress:**

1. Go to the **Settings** tab.  
2. Click **"Download Data"**.  
3. This saves a .json backup file (e.g., elvo\_planner\_backup.json) to your computer.

### **To Resume Work:**

1. Open planner.html.  
2. Go to **Settings**.  
3. Click **"Load Data"** and select your last backup file.  
4. Your dashboard will instantly populate with your tasks and courses.

## **📖 User Guide**

### **Assignments Board**

* **Creating Tasks:** Click the \+ New Task button. You can assign a priority (Low/Med/High) and link it to a Course.  
* **Moving Tasks:** Use the arrow icons \< and \> on the task card to move it between columns.  
* **Deleting:** Click the trash icon to remove a task permanently.

### **Courses**

* The app comes with default courses (Math, CS, History).  
* Add your own by going to the **Courses** tab and clicking the large dotted "Add Course" card.

### **Focus Timer**

* The timer continues running even if you switch tabs within the app (e.g., you can look at your Assignments while the timer ticks).  
* **Modes:**  
  * **Focus:** 25 Minutes  
  * **Short Break:** 5 Minutes  
  * **Long Break:** 15 Minutes

## **🛠️ Technical Overview**

This is a **Single File Application (SFA)**.

* **Structure:** HTML5  
* **Styling:** CSS3 with CSS Variables for theming.  
* **Logic:** Vanilla JavaScript (ES6+) for state management and DOM manipulation.  
* **External Assets:**  
  * Icons: FontAwesome (CDN)  
  * Fonts: Google Fonts (Inter)

### **Customizing Colors**

To change the color scheme, open planner.html in a text editor (like Notepad or VS Code) and edit the :root variables at the top of the \<style\> section:

:root {  
    \--accent-primary: \#6366f1; /\* Change this hex code \*/  
    \--bg-body: \#f8fafc;  
}

## **📄 License**

Free to use for personal and educational purposes.