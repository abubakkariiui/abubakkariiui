<img src="./horizon.svg" width="100%" alt="Abubakkar, full-stack developer. A fire lookout glows above a mountain valley at dusk.">

<p align="center">
  <strong><a href="https://abu-bakkar.netlify.app/">Explore my portfolio</a></strong> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/abubakkarmit">LinkedIn</a> &nbsp; · &nbsp;
  <a href="mailto:abubakkarmit@gmail.com">Email me</a>
</p>

Hi, I’m **Abubakkar** 👋 I build web apps with Angular, React, and Node.js. My favorite part of software architecture is figuring out where state belongs. When you switch chat rooms, for example, what makes the old room stop sending you messages?

I’m **open to full-stack roles**. If you’re building something I could help with, [tell me about it](mailto:abubakkarmit@gmail.com).

## Three projects to explore

### [Real-time chat](https://github.com/abubakkariiui/javascript-firebase-chat) · JavaScript + Firebase

Pick a username, join a room, and see new messages arrive as people send them. Firestore listens for changes in the current room and the browser remembers your username.

<details>
<summary><strong>Debug it with me</strong>  ·  Why are messages from the last room still showing up?</summary>

Imagine you switch from one room to another. The app clears the screen and starts listening to the new room. A moment later, someone posts in the old room and their message appears in your new conversation.

**What’s still running?** The old Firestore listener. Clearing the screen removes the messages you can see, but the listener keeps receiving new ones.

Firestore’s <code>onSnapshot()</code> returns a function that stops the listener. I save it as <code>this.unsub</code> and call it when you switch rooms.

[See how getChats and updateRoom work together →](https://github.com/abubakkariiui/javascript-firebase-chat/blob/main/chat.js)

</details>

### [Game database](https://github.com/abubakkariiui/game-database) · Angular + TypeScript

Browse a game collection, then open a title for a closer look. [Compare the two screens](https://github.com/abubakkariiui/game-database#readme) to see how the layout shifts from browsing to exploring one game.

### [Expense tracker](https://github.com/abubakkariiui/expense-tracker-with-graph) · React

Add an expense and see how it changes the spending chart. I built this course project to practice sharing state between a form, a list, and a chart. [Follow an expense through the code →](https://github.com/abubakkariiui/expense-tracker-with-graph/blob/main/src/App.js)

## My toolkit

- **Interface** · Angular, React, Redux, TypeScript, JavaScript, HTML, CSS, Sass
- **Server** · Node.js, Express, .NET
- **Data** · PostgreSQL, MongoDB, MySQL, Firebase, SQL Server, SQLite
- **Design & development** · Figma, Material UI, Bootstrap, Git, Azure, C++

---

<p align="center">
  <a href="https://www.youtube.com/channel/UCxjMApHw-_h83H7HZwYrsig">YouTube</a> &nbsp; · &nbsp;
  <a href="https://github.com/abubakkariiui?tab=repositories">All repositories</a> &nbsp; · &nbsp;
  <a href="https://www.buymeacoffee.com/abubakkarmit">Buy me a coffee</a>
</p>
