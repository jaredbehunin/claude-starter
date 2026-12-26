# Setting up

For a helper sitting beside the person whose computer it is. They sign in and choose their own
passwords; you read the steps.

Words you will meet:

- **VS Code**: a free program for working with a folder of files.
- **Extension**: an add-on for VS Code. Claude Code, the version of Claude that works on your files,
  comes as one.
- **Git**: a free program that keeps snapshots of a folder. VS Code uses it behind the scenes.
- **GitHub**: a website that stores a copy of the folder.
- **Repository**: a folder that Git looks after.

## 1. Accounts

1. **Claude.** Go to [claude.com/pricing](https://claude.com/pricing) and take out a paid plan, Pro or
   above. The free plan does not work with the extension.
2. **GitHub.** Go to [github.com/signup](https://github.com/signup) and create a free account. GitHub
   will ask to verify the email address. Turn on two-factor authentication too, which asks for a
   second proof as well as the password.

## 2. Programs

### Windows

3. **VS Code.** Download the Windows version from
   [code.visualstudio.com/download](https://code.visualstudio.com/download) and run the installer.
   Choose **User** setup if you are asked; it needs no administrator password. If a page offers
   GitHub Copilot CLI, choose **Don't add the copilot command**. It is a different product.
4. **Git.** Download the installer from
   [git-scm.com/install/windows](https://git-scm.com/install/windows), run it, and keep the answers it
   suggests.

### Mac

3. **VS Code.** Download the Mac version from
   [code.visualstudio.com/download](https://code.visualstudio.com/download). Open the downloaded file,
   drag **Visual Studio Code** into the Applications folder, and open it from there.
4. **Git.** This is the one step that needs a typed command. Open the Terminal app, type the line
   below, press Return, and follow the window that appears.

   ```
   xcode-select --install
   ```

### Both

5. If VS Code was already open, close it completely and open it again, so that it finds Git.
6. **The Claude Code extension.** In VS Code press `Ctrl+Shift+X` (Windows) or `Cmd+Shift+X` (Mac),
   search for **Claude Code**, check that the maker is Anthropic, and click **Install**.

## 3. A private copy of this starter

7. In the web browser, signed in to GitHub, open the starter's page:
   [github.com/jaredbehunin/claude-starter](https://github.com/jaredbehunin/claude-starter)
8. Above the list of files, click **Use this template**, then **Create a new repository**.
9. Under **Owner**, choose the person's own account. Type a name, such as `my-work`.
10. Choose **Private**, so that only they, and people they invite, can see it. Check this one twice.
11. Click **Create repository from template**.

## 4. Open it in VS Code

12. In VS Code press `Ctrl+Shift+P` (Windows) or `Cmd+Shift+P` (Mac). This opens the Command Palette,
    a search box for everything VS Code can do. Type **Git: Clone** and choose it. To clone is to
    bring a copy onto this computer.
13. Choose **Clone from GitHub**. Sign in through the browser when asked, then return to VS Code.
14. Pick the new repository from the list, and choose where on the computer to keep it, such as
    Documents.
15. When VS Code offers to open it, say yes. If it asks whether you trust the authors of the files,
    say yes for this folder. Claude can't work in it otherwise.

## 5. Meet Claude

16. Click `CLAUDE.md` in the list of files, so that a file is open. Then click the Claude icon, an
    orange starburst, at the top right. If it isn't there, open the Command Palette and run
    **Developer: Reload Window**.
17. Click **Claude.ai subscription** and finish signing in through the browser. If Claude asks whether
    to trust this folder, say yes.
18. Look at the mode name at the bottom of the box where you type. It should say **Manual**, which
    means Claude asks before it changes anything. If it says something else, click it and choose
    **Manual**.
19. Tell Git whose work this is. Type this to Claude, with the person's own name and email address:

    > Set my Git name to "Your Name" and my Git email to "you@example.com", for every project on this
    > computer. Then show me what you set.

    Claude shows the command and asks. Read it together, then click **Yes**. This is how every request
    works: read, then decide.

## 6. The first real job

20. Fill in the page about them. Type:

    > Help me fill in CLAUDE.md. Ask me one question at a time, then show me the page before you save
    > it.

21. Start a new session, so that Claude reads the finished page: open the Command Palette and run
    **Claude Code: Open in New Tab**.
22. Do something they need this week. Pick a small job that ends in a file. For example:

    > Here are my notes for Saturday's event. Turn them into a checklist with times and who does what,
    > and save it as saturday.md.

23. Open the file and read it together. Ask Claude to change whatever isn't right.

## 7. Save it and send it to GitHub

24. Press `Ctrl+Shift+G`. On a Mac this is the Control key too, not Cmd. It opens Source Control, the
    list of what has changed.
25. Point at the **Changes** heading and click **+**. This picks everything in the list for saving.
26. Type a short note in the box at the top, such as `First checklist`, and click **Commit**. The
    snapshot is now saved on this computer.
27. In the same panel, click **More Actions (...)**, then **Push**. Sign in if asked. The work is now in
    their private copy on GitHub.
28. Check it. Open the repository's page in the browser: the new file should be there, and the page
    should say **Private**.

Next time they can ask Claude to do steps 24 to 27: "Save this and push it."

Before you leave, read [HABITS.md](HABITS.md) together.

## If something is stuck

- **VS Code says Git is not found:** close VS Code completely and open it again. If that doesn't help,
  repeat step 4.
- **Saving complains about `user.name` or `user.email`:** repeat step 19.
- **No Claude icon:** open a file first, and make sure the folder is trusted: open the Command Palette
  and run **Workspaces: Manage Workspace Trust**.
- **Anything else with Claude:** see the
  [help page for the extension](https://code.claude.com/docs/en/vs-code-troubleshooting).
