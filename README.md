# Encom

Link to the website: https://rayxu134.github.io/encom/

A Simple Encrypter for Communication.

This is just a toy encrypter, **DO NOT use for serious purpose.**

## How does the encryption work

When encrypting, it does the following to the input:
1. Convert chinese words into pinyin by `pinyin-pro`.
2. Convert pinyin into zhuyin by `pinyin-to-zhuyin`.
3. Map zhuyin to alphabets and numbers by their position on keyboard, let's call the result `letnum`, because it's constructed with letters and numbers.
4. Now, we have some sets of letnum, each set means a chinese word, if the last character of the letnum is a number, we'll repeat the previous character by the number times, and remove the number from the letnum.
For example, if the letnum is `su3/cl3`, after this step, it will be `suuu/clll`.

## Why I made it.

One day, when I was chatting with my cousin on FB, he used zhuyin to talk,
I saw that and felt it's quite interesting, and I thought it will be cool to have a tool that can help us do this kind of "encryption".
At that time, I'm also interested in frontend development, so I made this project to both chat with my cousin and practice my skills of frontend development.