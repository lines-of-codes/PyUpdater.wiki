Some of you reading this tutorial may know that PyUpdater require a **"Version Webpage"**.

This tutorial will help you to set up **Version Webpage**.

## Website setup
This is website required.

To setup a website, I recommended to do this:
1. Get domain from domain provider. (Recommended*: [freenom.com](https://freenom.com))
2. Get a hosting provider. (Recommended*: [profreehost.com](https://profreehost.com))
3. Select a location to save your **Version Webpage**. (For beginners: Mostly have to be inside "htdocs" folder to be able to upload files.)
4. Create a new file. (Must end with **.html** or **.htm**)
5. Write: `<pre id="content">[Software Name (No spacing)] [Software version]</pre>` (Version number must replace . with ,), (No double quotes.)

Example: `<pre id="content">Hello_World 1,0,0,0</pre>`, `<p id="content">PyUpdater 1,0,0,0</p>`

**Important:** Version string **MUST have EXACTLY 4 numbers.**

**Future Version**: If you want to insert more software, Doing it like this:
<pre **id='content'**>PyUpdater 1,0,0,0
    MCPPM 1,1,0,0
</pre>

Note: * It doesn't have to be this provider

## Configuration
In the "Version Checking" section, After setting up a webpage, Click "Settings" then Enter your webpage URL.

(For beginners: If you upload to 'htdocs' it should be "http://your-domain.com/filename.html" (Which 'your-domain.com' should be your real domain. and filename.html should be your real file name.))