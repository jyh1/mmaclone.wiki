# Welcome to the mmaclone wiki!

## About this project
I am a fan of the `Wolfram Mathematica`, it is a fantastic tool to fiddle around with equations or analyze the experimental data and do a lot of cool stuffs. Having spent plenty of time on it, I think it is a good way to test my understanding by cloning it from scratch. Albeit I have spent a lot of time on it, due to my lack of experience, the project is still somewhat elementary, and has many design errors which are impossible to fix without a thorough refactor. Anyway, considering my limited coding skills, I am still quite gratified that the program runs smoothly and could execute some non-trivial programs nicely.  

## Details of implementation
### Parser
I have absolutely no experience in writing a parser before, and I don't have much interest in it, it's too complicated for me. At first, I implemented a simple lisp-like parser, and paid more attention to the actual evaluation. I soon found the lisp-like syntax tedious, and it's annoying that it felt like I was not working on `Mathematica` but some dialect of Lisp. I finally decided to mimic the 