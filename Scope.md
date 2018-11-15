# Anti-scope

What chamber will never be and never do.

## Chamber is *not* a general-purpose environment variable transformation engine

[label:invalid-do-it-with-sh](https://github.com/segmentio/chamber/labels/invalid-do-it-with-sh)

If Chamber exports env vars like `FOO_BAR=baz` and you want them to look like `FOO_bar=baz`, you should do that in Bash. Chamber follows the Unix philosophy of doing one thing and and one thing well.