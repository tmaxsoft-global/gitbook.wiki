Welcome to the gitbook wiki!

## I. Prerequisite
1. Install git-scm
- git binary
- https://git-scm.com/downloads
2. Install gitbook editor
- Editor for gitbook project
- https://legacy.gitbook.com/editor
3. Install pandoc
- To migrate word doc to markdown
- https://pandoc.org/
4. Install MarkdownPad2 (Optional)
- http://markdownpad.com/

## II. How to migrate and create a new gitbook project on github
1. create an github project

2. convert docx to markdown
```
pandoc -f docx -t markdown_strict --extract-media . -o tjesmgr.md "Using tjesmgr JCL SCAN (JEM).docx"
```
3. create a new gitbook project and copy and paste the markdown data
- try to split the markdown data into multiple pages for the performance

4. do a save and push it to the github repository 
