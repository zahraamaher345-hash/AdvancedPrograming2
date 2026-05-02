 # Lab Report

## 1: Important Commands
- pwd  
- ls  
- ls -la  
- cd  
- mkdir  
- cp  
- mv  
- rm  
- cat  
- head -n  
- tail -n  
- grep  
- printf  
- wc  
- echo  
- source  
- export  
- cat  
- cut  

## 2: Git Commands
- git init  
- git add .  
- git commit -m "..."  
- git log --oneline  
- ./scripts/report.sh  

## 3: Result of Executing Command git log --oneline
<p align="center"><strong>Output of the command</strong></p>

## 4: Short Assessment Questions

1. **What is the difference between > , >> , and &>?**  
   - > : Redirects standard output (stdout) to a file with overwrite.  
   - >> : Redirects standard output to a file with append.  
   - &> : Redirects both standard output and error messages (stdout + stderr) to a file.  

2. **When do we use source instead of ./script.sh?**  
   - source script.sh runs the script in the current shell session, preserving variables and functions after execution.  
   - ./script.sh runs the script in a subshell, so variables are lost after execution.  

3. **What is the difference between && and ||?**  
   - && : Executes the second command only if the first succeeds.  
   - || : Executes the second command only if the first fWhy do we use branches in Git?es in Git?**  
   - To separate development and experimentation from the stable version.  
   - To support teamwork, code review, and safe feature tesWhat is the role of ssh-agent?ssh-agent?**  
   - Manages SSH keys for the user.  
   - Caches passphrases to avoid repeated entry when connecting to servers.
