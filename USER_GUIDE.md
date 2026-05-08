# Smart Student Task Manager - User Guide

## Welcome! 👋

The Smart Student Task Manager is your personal academic assistant for organizing and tracking daily tasks. This guide will help you get started.

---

## 🚀 Getting Started

### First Launch
1. When you first open the app, it shows a **loading screen** (2 seconds)
2. The app simulates fetching tasks from a server
3. After loading, you'll see 3 sample tasks
4. These tasks are now saved on your device

### Home Screen Overview
- **AppBar**: Shows "Task Manager" title and total task count
- **Task List**: Displays all your tasks in cards
- **Floating Action Button**: Plus (+) icon to add new tasks
- **Empty State**: Shows helpful message if no tasks exist

---

## 📋 Task List Features

### Viewing Tasks
- Each task card displays:
  - ✓ **Status Icon**: Circle (pending) or checkmark (completed)
  - ✓ **Task Title**: Main subject of the task
  - ✓ **Description**: Brief details about the task
  - ✓ **Delete Button**: Red trash icon on the right

### Marking Tasks Complete
- **Tap the status icon** (circle or checkmark) on the left
- Completed tasks show:
  - ✓ Green checkmark icon
  - ✓ Strikethrough text on title
  - ✓ Status saved automatically

### Viewing Task Details
- **Tap anywhere on the task card** (except buttons)
- A dialog appears showing:
  - Full task title
  - Complete description
  - Current status (Completed/Pending)
  - Creation timestamp

### Deleting Tasks
- **Tap the red trash icon** on the right
- Task is removed from the list
- **Undo option** appears in the notification
- Tap "Undo" within a few seconds to restore the task

---

## ➕ Adding New Tasks

### Step 1: Open Add Task Screen
- Tap the **blue plus button** (Floating Action Button)
- Screen transitions to "Add New Task" form

### Step 2: Fill Task Title
- **Field**: "Task Title"
- **Requirements**:
  - Cannot be empty
  - Minimum 3 characters
  - Example: "Complete assignment"

### Step 3: Fill Task Description
- **Field**: "Task Description"
- **Requirements**:
  - Cannot be empty
  - Provide meaningful details

### Step 4: Submit
- **"Add Task" Button**: Saves the task
- **"Cancel" Button**: Goes back without saving

### Validation Errors
If you see error messages:
- ❌ "Task title cannot be empty" → Enter a title
- ❌ "Task title must be at least 3 characters" → Make title longer
- ❌ "Description cannot be empty" → Add details

---

## 💾 Data Persistence

### Automatic Saving
- Tasks are automatically saved after each action:
  - ✓ Adding a new task
  - ✓ Marking complete/incomplete
  - ✓ Deleting a task

### Local Storage
- All data stored on your device
- No internet required after first launch
- Tasks persist even after closing and reopening the app

### First Launch Only
- First time: Loads sample tasks from simulated server (2-second wait)
- Subsequent launches: Instantly shows your saved tasks

---

## 🎯 Usage Scenarios

### Scenario 1: Create Your First Custom Task
1. Open app and wait for initial load
2. Tap the **+** button
3. Enter title: "Study Chapter 3"
4. Enter description: "Read and take notes on thermodynamics"
5. Tap "Add Task"
6. New task appears in your list

### Scenario 2: Complete a Task
1. Find the task in your list
2. Tap the **circle icon** on the left
3. Icon turns into a **green checkmark**
4. Title gets a **strikethrough**
5. Mark it back as incomplete by tapping again

### Scenario 3: Check Task Details
1. Tap anywhere on the task card (except buttons)
2. Dialog appears with full information
3. Tap "Close" to dismiss

### Scenario 4: Delete and Undo
1. Tap the **red trash icon**
2. Task disappears and notification appears
3. If you regret: Tap "Undo" in the notification
4. Task is restored

---

## 🎨 User Interface Guide

### Color Meanings
- **Blue**: Primary brand color (buttons, accents)
- **Green**: Completed tasks (checkmark icon)
- **Grey**: Pending tasks (circle icon)
- **Red**: Danger actions (delete button)

### Icons Explained
| Icon | Meaning |
|------|---------|
| ⭕ | Task not yet started |
| ✓ (Green) | Task completed |
| + | Add new task |
| 🗑️ (Red) | Delete task |
| 📋 | Loading tasks |

### Screen Sizes
- **Mobile** (< 600px width): Optimized padding and spacing
- **Tablet** (≥ 600px width): Comfortable larger spacing

---

## ⚠️ Tips & Tricks

### Best Practices
1. ✓ Use clear, descriptive task titles
2. ✓ Add meaningful descriptions with due dates or requirements
3. ✓ Mark tasks complete as you finish them
4. ✓ Review your task list daily
5. ✓ Delete completed tasks to keep list manageable

### Frequently Asked Questions

**Q: Will my tasks be saved if I close the app?**
A: Yes! All tasks are saved locally on your device automatically.

**Q: Can I access tasks from multiple devices?**
A: Currently, tasks are stored locally on each device. This is planned for future versions.

**Q: Can I edit a task after creating it?**
A: Currently, you can delete and recreate it. Editing is planned for future updates.

**Q: Is there a limit to how many tasks I can create?**
A: No! Create as many tasks as you need.

**Q: What if I accidentally delete a task?**
A: Tap "Undo" in the notification that appears immediately after deletion.

**Q: Why does the app take 2 seconds to load on first launch?**
A: This simulates fetching data from a server. Subsequent launches are instant.

---

## 🔧 Troubleshooting

### Issue: App crashes on startup
**Solution**: 
- Uninstall and reinstall the app
- Clear app data and restart

### Issue: Tasks not saving
**Solution**:
- Ensure you tap "Add Task" button
- Check that all validation errors are resolved

### Issue: Tasks disappear
**Solution**:
- First check if you accidentally deleted them (look for undo option)
- Restart the app to reload from storage

### Issue: App runs slowly
**Solution**:
- With many tasks (100+), delete some to improve performance
- Restart the app

---

## 📱 Supported Devices

- **Android 5.0+**
- **iOS 11.0+**
- **Web (Chrome, Firefox, Safari)**
- **Windows, macOS, Linux** (Desktop versions)

---

## 🎓 Academic Use Cases

### Study Planning
- Create tasks for each subject/chapter
- Track reading assignments
- Organize project milestones

### Assignment Management
- Add due dates in description
- Mark complete when submitted
- Keep historical record

### Exam Preparation
- Break study topics into tasks
- Mark topics as reviewed
- Quick reference for what's covered

### Time Management
- Break large projects into smaller tasks
- Visualize workload
- Stay organized and on-track

---

## 💡 Pro Tips

1. **Group Related Tasks**: Create task titles that show topics
   - "Math: Chapter 5 Exercises"
   - "English: Essay Outline"
   - "CS: Assignment Part 1"

2. **Use Descriptions Effectively**:
   - Add due dates: "Due: Friday 5 PM"
   - Add resources: "Textbook pages 45-67"
   - Add requirements: "Include 3 sources"

3. **Daily Routine**:
   - Review incomplete tasks each morning
   - Mark completed tasks each evening
   - Add new tasks as needed

4. **Organize by Subject**:
   - Similar tasks for one subject
   - Easier to find and manage
   - Better study focus

---

## 🔐 Privacy & Data

- ✓ All data stored locally on your device
- ✓ No data sent to external servers (except initial simulation)
- ✓ No accounts required
- ✓ No personal information collected
- ✓ Complete privacy control

---

## 📞 Support

For issues or suggestions:
1. Check this user guide
2. Try troubleshooting steps above
3. Restart the app
4. Reinstall if problems persist

---

## 🎉 Enjoy Using Smart Student Task Manager!

Stay organized, stay productive, and excel in your studies! 📚✨

**Version**: 1.0.0
**Last Updated**: May 6, 2026
