# Like: Clean and concise syntax

What I like about Python is its clean and yet concise syntax.

You don't need esotheric constructs, just words and a few symbols with a well-defined meaning.
The symbols are not used in clusters.

For example:

`x[s]` always means: Get the element with the index or name `s` from the container `x`.
There are no pointers and addresses, so no `&` or `*`.
Well, the `*` is kind of syntactic sugar for packing/unpacking sequences as arguments, but for most part, you don't need it.

The readability of a Python program is unbeatable.

Quite the opposite of this are languages like Perl, or the various C descendents including Rust, Zig, etc.

In these languages, we often see lots of symbols and type overhead.

These constructs make code unneccessarily difficult to understand while reading, and when writing code, they cause typing overhead (more keyboard input) which also distracts the developers from their task to write an algorithm.

Perl programs, in particular, looks cryptic to me. There are reasons why it is not very popular now.

# Dislike: Implicit casts

Implicit casting is evil!

I think that implicit casting is a reason for 10% or so of all bugs in production code.

Some examples for implicit conversions:

DATE <-> VARCHAR2 in Oracle SQL and PL/SQL.
The fact that this is even possible at all shows that this was inventend in the U.S., without thinking about I18N at that time.

Python **2** used implicit conversion between byte sequences (`str`) and text (`unicode`), assuming ASCII encoding.
This caused a lot of bugs in programs used in Germany, where umlauts are needed.

# Like: Distinct types

# Like: Clean error handling

# Like: Security by default

Ada shines in this regard, followed by Rust (though as I said, I don't really know Rust).

With Python or Java, or generally all those languages with automatic memory management, a lot of memory bugs are just not possible.

# Dislike:

To be continued.