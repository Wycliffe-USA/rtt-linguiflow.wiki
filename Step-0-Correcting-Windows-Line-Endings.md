If your operating system is Windows, then chances are your Git is not set to keep line endings as \n instead of \r\n (also known as "line feed" LF as opposed to "carriage return line feed" CRLF). Follow these steps to correct it.

1. In Git shell, `git config --global core.autocrlf true`

2. In a non-formatted text editor (preferably through `vim` or `nano`), save the following text into the file `.gitattributes` in your local repository's primary directory:

     ```
     # Auto detect text files and perform LF normalization
     
     * text=auto
     
     * text eol=lf
     
     # Custom for Visual Studio
     
     *.cs     diff=csharp
     
     # Standard to msysgit
     
     *.doc     diff=astextplain
     
     *.DOC     diff=astextplain
     
     *.docx diff=astextplain
     
     *.DOCX diff=astextplain
     
     *.dot  diff=astextplain
     
     *.DOT  diff=astextplain
     
     *.pdf  diff=astextplain
     
     *.PDF     diff=astextplain
     
     *.rtf     diff=astextplain
     
     *.RTF     diff=astextplain
     ```

3. In Git shell, `git add . -u` Expect to see a few `CRLF changed to LF`-type outputs.

4. In Git shell, `git commit -m "Saving files before refreshing line endings"`

5. In Git shell, `git rm --cached -r .` Expect to see a lot of `rm <file>` as outputs.

6. In Git shell, `git reset --hard`

7. In Git shell, `git add .` Expect to see a lot of `warning: CRLF will be replaced by LF in file` as outputs

8. In Git shell, `git commit -m "Normalize all the line endings"`

9. Go to [Step 1](https://github.com/Wycliffe-USA/rtt-linguiflow/wiki/Step-1---Preparing-The-Git-Repository)