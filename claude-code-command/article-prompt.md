write a zeen article
## topic
i tried if claude code can underdtand / command if the command is not at the start
## why 
im a cursor and claude code user, in cursor , if we use / command , they are highlighted like the image claude-code-command/image.png
but in claude code since claude code is running in terminal, refer to imgae claude-code-command/image copy.png / commmand not be hightlighted, and just in case input / at first they will show the command list refer to imgage claude-code-command/image copy 2.png
so i want to make ture if / command works if i use it In the middle of the prompt
## result
by my test, claude code can 
Claude Code can recognize /commands in the middle of prompts

## how i tested
i input the prompt in my project (github :  https://github.com/ryoshumei/add-to-calendar )

Look at scripts/supabase-client.js and background.js,
  then /sc:analyze for security vulnerabilities in the authentication flow 
then /new 

and i got

⏺ I'll analyze the authentication flow for security vulnerabilities. Let me
  start by reading both files.

⏺ Read(scripts/supabase-client.js)
  ⎿  Read 301 lines

⏺ Read(background.js)
  ⎿  Read 510 lines

⏺ Now let me run a comprehensive security analysis on the authentication
  flow.

> /sc:analyze is running… --focus security scripts/supabase-client.js 
background.js 

⏺ Security Analysis Report: Authentication Flow

（Omit a bunch of output）

## inpection 
we can see > /sc:analyze is running…  that meand /sc:analyze is recognized
but /new doesnt be run at the end

at least we can know Claude Code can recognize /commands in the middle of prompts not only when at the first of prompt

## more info
command start with /sc: is from https://github.com/SuperClaude-Org/SuperClaude_Framework

/new is build in command to clear current context




