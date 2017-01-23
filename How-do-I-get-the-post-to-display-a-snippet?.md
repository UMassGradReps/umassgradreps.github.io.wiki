Ever notice that some entries are truncated with a "Read More" link?


To get this link, (1) make sure you are using the [info.html](https://github.com/UMassGradReps/umassgradreps.github.io/blob/master/_layouts/info.html) or [post.html](https://github.com/UMassGradReps/umassgradreps.github.io/blob/master/_layouts/post.html) layouts, and (2) make sure you add `<!-- break -->`, with an extra space on either side. For example, assuming we have the snippet:

```
Some text I want to you to see on the main page blah blah blah...

<!-- break -->

Some text only available later!
```



## How does it work?
The [info.html](https://github.com/UMassGradReps/umassgradreps.github.io/blob/master/_layouts/info.html) or [post.html](https://github.com/UMassGradReps/umassgradreps.github.io/blob/master/_layouts/post.html) each have metadata associated with them, at the top of their files. This metadata contains the line `excerpt_separator: <!--break-->`, and code to truncate the the preview of the code when it sees this token.