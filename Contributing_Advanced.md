Contributing: Getting Started
=============================

Here you will find in-depth instructions on contributing to the book.

Getting your tools together
---------------------------

In this guide, we will focus on the minimum amount of tools necessary to get you to contributing as fast as possible!

Here is what you need:

- **Ghostwriter**: A simple markdown editor, you can find it here: <https://ghostwriter.kde.org/download/>
- **Gitnuro**: A Git client, you can find it here: <https://gitnuro.com/>

You don't actually need the tools to build the book if you just want to add some text.

Preparing your Git repository
-----------------------------

First of all, you will need to "fork" the repository: that means making your own copy of it. This way you can add everything you want and have your own "working copy".

If you have a GitHub account, just go to the main repository and look for the "fork" button:

![Forking the repo 1/2](./images/fork_1.png)

GitHub will ask for confirmation and where to fork the repository (usually, by default, it will be your personal account):

![Forking the repo 2/2](./images/fork_2.png)

After confirming the fork, you will have a copy of the repository in your GitHub account.

-----------

Now we need to configure out own local copy using Gitnuro. So let's open it. You will find yourself in front of this window:

![Cloning the repo 1/5](./images/cloning_1.png)

Now we click on the "Clone a repository" button. We will see that Gitnuro asks for an URL and a folder.

![Cloning the repo 2/5](./images/cloning_2.png)

Let's go on GitHub, on the repository we just cloned (on the title it should show `<your_Account>/2DGD_F0TH`), click on the "Code" button and copy the URL shown in the HTTPS tab.

![Cloning the repo 3/5](./images/cloning_3.png)

We fill the Gitnuro interface with the URL and the folder we want to save the repository in:

![Cloning the repo 4/5](./images/cloning_4.png)

After that, we click on "Clone" and wait. When the cloning is completed, we will see a new folder, called `2DGD_F0TH` and Gitnuro's interface will show the status of the repository. More on that later.

![Cloning the repo 5/5](./images/cloning_5.png)

Your first contribution
-----------------------

This ebook is written in a flavour of what is called "Markdown": a way to write pure text and add more "meaning" to it, using symbols.

To learn more about markdown, I'll leave you to the amazing guide by im-luka: [You can find it here](https://github.com/im-luka/markdown-cheatsheet/blob/main/complete-markdown-cheatsheet.pdf)

### Differences with standard Markdown

In addition to what is in standard markdown, in this book you can write "boxes", which are used to highlight trivia, pitfalls, tips and notes.

Let's imagine you want to write a "tip" box. The text would look like this:

```
:::: tip ::::
This is a tip box, here you will find tips that are loosely related to the chapter at hand. These small tips will help you make a better game, or wiggle your way through something difficult.
:::::::::::::
```

It will show in the book like this:

![Tip Box](./images/tip.png)

There are 5 box types you can use:

- tip
- pitfall
- trivia
- note
- wizardry

-------

Another difference is how code listings are inserted in the book. It is a bit convoluted but it all boils down to the following text:

~~~
```{src="introduction/example" caption="Example code listing"}
```
~~~

This piece of code will automatically take the piece of code that is named "example" from the "introduction" subfolder under every folder in `dynamic_listings` and add "Example code listing" as a caption.

--------

Another difference is math: this book uses LaTeX's math mode, so each formula is enclosed in one or two dollar symbols.

One dollar symbol per side will create an "inline" formula, while using two per side will put the formula on its own.

Here's an example of a math formula:

```
$$a \land b = c$$
```

This will show the following formula, in a line on its own, separated from the rest of the text:

![Simple Formula](./images/formula.png)
