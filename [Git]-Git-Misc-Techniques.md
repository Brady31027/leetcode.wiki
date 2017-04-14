### git remove : [StackOverflow](http://stackoverflow.com/questions/2047465/how-can-i-delete-a-file-from-git-repo)

Remove both local and repo
<pre>
git rm file1.txt
git commit -m "remove file1.txt"
git push origin master
</pre>
or
<pre>
git rm -r dir/
git commit -m "remove dir"
git push origin master
</pre>

Remove repo but keep local
<pre>
git rm --cached file1.txt
git commit -m "remove file1.txt from remote repo"
git push origin master
</pre>
or
<pre>
git rm --cached -r dir/
git commit -m "remove dir from remote repo"
git push origin master
</pre>