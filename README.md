# Notes-making-app
A user-friendly Notes Making Application to create, edit, delete, search, and organize personal notes with a simple and responsive interface.

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Smart Notes Making App</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="container">

        <header>
            <h1>📝 Smart Notes</h1>
            <button onclick="openNoteForm()">+ Add Note</button>
        </header>

        <div class="search">
            <input type="text" id="searchInput"
                   placeholder="Search your notes..."
                   oninput="displayNotes()">
        </div>

        <div class="categories">
            <button onclick="filterNotes('All')">All</button>
            <button onclick="filterNotes('Personal')">Personal</button>
            <button onclick="filterNotes('Study')">Study</button>
            <button onclick="filterNotes('Work')">Work</button>
            <button onclick="filterNotes('Other')">Other</button>
        </div>

        <div id="noteForm" class="form-box">
            <h2 id="formHeading">Create New Note</h2>

            <input type="text" id="title"
                   placeholder="Enter note title">

            <select id="category">
                <option value="Personal">Personal</option>
                <option value="Study">Study</option>
                <option value="Work">Work</option>
                <option value="Other">Other</option>
            </select>

            <textarea id="content"
                      placeholder="Write your note here..."></textarea>

            <button onclick="saveNote()">Save Note</button>
            <button class="cancel" onclick="closeNoteForm()">Cancel</button>
        </div>

        <h2>My Notes</h2>
        <div id="notesContainer" class="notes-container"></div>

    </div>

    <script src="script.js"></script>
</body>
</html>
