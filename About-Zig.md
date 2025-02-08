Recently, I wanted to create a small utility program without external dependencies for my job.

And I needed this at least for Windows and Linux.

First, I prototyped this program in Python, because at least for me, this is the quickest way to make something work.

Then I asked AI to generate an equivalent Zig program, because I read that Zig can create really small and fast executables, even cross-platform.

The AI obviously didn't know much about Zig. The program generated looked reasonable at first sight (I didn't know anything about Zig's syntax etc).
But while it was a snap to install Zig install, it took me hours to make this program work.
I came to the conclusion that the AI had created some strange mixture of Zig and Rust.

Reading the documentation of Zig to make my little program work, I discovered that Zig not only is good for creating small executables, but also has some very exciting features for a low-level language.

And actually, once the compiler accepted the program, it worked! This is something which doesn't happen too often when learning a new language.

Things I find interesting in Zig:

The `comptime` feature.

The `defer` and `errdefer` statements.

The `try` statement.

The error handling concept, including the `!`.

The performance of the compiler and of the resulting programs.

The exact control over every bit, if I want it.

The exact control over memory.

Things that are not so great:

The program ends up with a lot of try statements, because if one deals with the OS, a lot of different errors can occur and it is usually not reasonable to try to actually handle them in a function.

Sometimes one would like additional information for an error.
Of course, one can use tagged unions or other ways to give this info to the caller.
I know this from PL/SQL, and actually, it is not really an issue. 
