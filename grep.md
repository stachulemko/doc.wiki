<html>
<body>
<!--StartFragment--><p data-start="135" data-end="231" class=""><strong data-start="135" data-end="175">Syntax of grep Command in Unix/Linux</strong><br data-start="175" data-end="178">
The basic syntax of the <code data-start="202" data-end="208">grep</code> command is as follows:</p>
<pre class="!overflow-visible" data-start="233" data-end="271"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">css</div><div class="sticky top-9"><div class="absolute bottom-0 right-0 flex h-9 items-center pr-2"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Kopiuj"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Kopiuj</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre"><span><span>grep </span><span><span class="hljs-selector-attr">[options]</span></span><span> pattern </span><span><span class="hljs-selector-attr">[files]</span></span><span>
</span></span></code></div></div></pre>
<ul data-start="273" data-end="561">
<li data-start="273" data-end="354" class="">
<p data-start="275" data-end="354" class=""><strong data-start="275" data-end="288">[options]</strong>: These are command-line flags that modify the behavior of grep.</p>
</li>
<li data-start="355" data-end="428" class="">
<p data-start="357" data-end="428" class=""><strong data-start="357" data-end="370">[pattern]</strong>: This is the regular expression you want to search for.</p>
</li>
<li data-start="429" data-end="561" class="">
<p data-start="431" data-end="561" class=""><strong data-start="431" data-end="442">[files]</strong>: This is the name of the file(s) you want to search within. You can specify multiple files for simultaneous searching.</p>
</li>
</ul>
<hr data-start="563" data-end="566" class="">
<h3 data-start="568" data-end="605" class="">Options Available in grep Command</h3>
<div class="overflow-x-auto contain-inline-size">
Option | Description
-- | --
-c | Prints only a count of the lines that match a pattern
-h | Display the matched lines, but do not display the filenames
-i | Ignores case for matching
-l | Prints only the names of files with matching lines
-n | Display the matched lines and their line numbers
-v | Prints all lines that do not match the pattern
-w | Match whole word
-x | Prints only matches that match the whole line
-e exp | Specifies expression with this option. Can use multiple times
-f file | Takes patterns from file, one per line
-r | Recursively search subdirectories
-o | Print only the matched parts of a matching line, each such part on a new line
-m num | Stop reading the file after num matches
-B num | Print num lines of leading context
-A num | Print num lines of trailing context
-C num | Print num lines of leading and trailing context

</div><!--EndFragment-->
</body>
</html>