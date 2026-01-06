# Markdown formatting rules

A Markdown file (often with the extension .md or .markdown) is a plain text file formatted using a lightweight markup language designed to be easy to read, write, and could be easily converted into an HTML document or a PDF file.

Markdown files are widely accepted as a standndard to create documentations across the world. Created in 2004 by John Gruber and Aaron Swartz. Later accepted by GitHub (origin 2008) as a standard for documentation.

## Benefits of using markdown files for documentation

- simple syntax
- No formatting rules such as font family (plane text files), hence could be opened by any text editor on any OS(Windows, macOS, Android, iOS, Linux)
- Easy conversion to PDF or HTML
- Widely accepted and practiced by engineering community for documentation

## GitHub Flavored Markdown (GFM)

When writing documentation intended for GitHub repositories, **GitHub Flavored Markdown (GFM)** should be treated as the **source of truth**.

GitHub uses its own Markdown parser that extends basic Markdown with additional features and restrictions.
Anything not supported by GitHub’s renderer will ***not display correctly*** in README files, issues, pull requests, or wikis.

> 📘 Official Reference
>
> **GitHub Docs** – *Basic writing and formatting syntax*  
> <https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax>

### Why GitHub Documentation Matters More Than Generic Markdown Guides

- GitHub is the final rendering platform for most engineering documentation
- Editors (VS Code, Typora, Obsidian) may support non-standard syntax
- GitHub only renders GFM-compliant syntax

## Basic Syntax

These are the elements outlined in John Gruber’s original design document. All Markdown applications support these elements.

### Heading

To create a heading, ***add 1 to 6*** `#` symbols before your heading text. The number of `#` you use will determine the hierarchy level and typeface size of the heading.

> \# A first-level heading  
> \## A second-level heading  
> \### A third-level heading

> [!NOTE]
> **GitHub** creates table of contents on using multiple headers in a file and the contents acts as the section navigation links.

### Horizontal Rule

You can create a Horizontal Rule ***(section devider)*** by using `---` in a new line.

## Styling text

You can indicate emphasis with bold, italic, strikethrough, subscript, or superscript text in comment fields and .md files.

| Style                  | Syntax            | Example                                  | Output                                 |
| ---------------------- | ----------------- | ---------------------------------------- | -------------------------------------- |
| Bold                   | `** **`           | **This is bold text**                    | This is bold text                      |
| Italic                 | `* *`             | `_This text is italicized_`              | *This text is italicized*              |
| Strikethrough          | `~~ ~~` or `~ ~`  | ~~This was mistaken text~~               | This was mistaken text                 |
| Bold and nested italic | `** **` and `* *` | `**This text is _extremely_ important**` | **This text is *extremely* important** |
| All bold and italic    | `*** ***`         | `***All this text is important***`       | ***All this text is important***       |
| Subscript              | `<sub> </sub>`    | `This is a <sub>subscript</sub> text`    | This is a subscript text               |
| Superscript            | `<sup> </sup>`    | `This is a <sup>superscript</sup> text`  | This is a <sup>superscript</sup> text  |
| Underline              | `<ins> </ins>`    | `This is an <ins>underlined</ins> text`  | This is an <ins>underlined</ins> text  |

### Quoting text

You can quote text with a `>`.  

**Text that is not a quote.**
> Text that is not a quote

### Quoting code

You can call out code or a command within a sentence with single backticks. The text within the backticks will not be formatted.

Use `git status` to list all new or modified files that haven't yet been committed.

To format code or text into its own distinct block, use triple backticks.

**Some basic git commands are:**

```git
git status
git add
git commit
```

### Links

You can create an inline link by wrapping link text in brackets [ ], and then wrapping the URL in parentheses ( ).

Reference document source:  
  [GitHub Flavoured Markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#links).

### Relative links

You can define relative links and image paths in your rendered files to help readers navigate to other files in your repository.

*A relative link is a link that is relative to the current file.*
Example:

Go through the repository [Readme](/README.md) to learn about the covered topics.

 ***Links starting with `/` will be relative to the repository root. You can  use all relative link operands, such as `./` and `../`.***

### Custom anchors

 You can use standard HTML anchor tags (<a name="unique-anchor-name"></a>) to create navigation anchor points for any location in the document. To avoid ambiguous references, use a unique naming scheme for anchor tags, such as adding a prefix to the name attribute value.

 > [!NOTE]  
 Custom anchors will not be included in the document outline/Table of Contents.

 You can link to a custom anchor using the value of the name/id attribute you gave the anchor. The syntax is exactly the same as when you link to an anchor that is automatically generated for a heading.

 For example:

Some body text of this section.

 <a id="my-custom-anchor-point"></a>
Some text I want to provide a direct link to, but which doesn't have its own heading.  
(… more content…)

> [A link to that custom anchor](#my-custom-anchor-point)

### Line breaks

If you're writing in issues, pull requests, or discussions in a repository, GitHub will render a line break automatically.

However, if you are writing in an .md file, the example above would render on one line without a line break. To create a line break in an .md file, you will need to include one of the following:  

- Include two spaces at the end of the first line.
  > This example  
    Will span two lines  
- Include a backslash at the end of the first line.
  > This example  
    Will span two lines
- Include an HTML single line break tag at the end of the first line.
  > This example<br/>
    Will span two lines

If you leave a blank line between two lines, both .md files and Markdown in issues, pull requests, and discussions will render the two lines separated by the blank line:

> This example
>
> Will have a blank line separating both lines

### Image

You can display an image by adding `!` and wrapping the alt text in `[ ]`. Alt text is a short text equivalent of the information in the image. Then, wrap the link for the image in parentheses `()`.

![alt text](https://www.markdownguide.org/assets/images/tux.png)

### Lists

You can make an unordered list by preceding one or more lines of text with `-`.

- Dennis Ritchie (c)
- Brendan Eich (JavaScript)
- Guido Van Rossum

To order your list, precede each line with a number.

*The following are some of the good learning resources for developers.*

1. MDN docs
2. w3schools.com
3. udemy

### Task List

- [x] Write the press release
- [ ] Update the website
- [ ] Contact the media

### Using emojis

You can add emoji to your writing by typing `:EMOJICODE:`, a colon followed by the name of the emoji.

@octocat :+1: This PR looks great - it's ready to merge! :shipit:

Typing `:` will bring up a list of suggested emoji. The list will filter as you type, so once you find the emoji you're looking for, press Tab or Enter to complete the highlighted result.

For a full list of available emoji and codes, see the [Emoji-Cheat-Sheet](https://github.com/ikatyang/emoji-cheat-sheet/blob/github-actions-auto-update/README.md).

### Paragraphs

You can create a new paragraph by leaving a blank line between lines of text.

### Footnote

You can add footnotes to your content by using this bracket syntax:

> Here is a simple footnote[^1].
>
> A footnote can also have multiple lines[^2].
>
> [^1]: My reference.
> [^2]: To add line breaks within a footnote, add 2 spaces to the end of a > line.  
> This is a second line.

### Alerts

To add an alert, use a special blockquote line specifying the alert type, followed by the alert information in a standard blockquote. Five types of alerts are available:

> [!NOTE]
  Useful information that users should know, even when skimming content.

> [!TIP]
  Helpful advice for doing things better or more easily.

> [!IMPORTANT]
  Key information users need to know to achieve their goal.

> [!WARNING]
  Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
  Advises about risks or negative outcomes of certain actions.

### Hiding content with comments

You can tell GitHub to hide content from the rendered Markdown by placing the content in an HTML comment.

<!-- This content will not appear in the rendered Markdown -->

### Ignoring Markdown formatting

You can tell GitHub to ignore (or escape) Markdown formatting by using \ before the Markdown character.

Let's rename \*our-new-project\* to \*our-old-project\*.

### Definition List

<dl>
<dt>Term: </dt>
<dd>Defination</dd>
</dl>

> [!NOTE]
> Defination list is not natively suppoted by **GFM**. However, because GitHub allows the use of some HTML tags within Markdown, you can create them using raw HTML.

### Strikethrough

~~The world is flat.~~

### Highlight

I need to highlight these ==very important words==.

### Subscript

H<sub>2</sub>O

### Superscript

X<sup>2</sup>

### Recommended VS Code Extensions for Markdown

While Markdown is just plain text, **editor support significantly improves productivity and consistency.**
The following VS Code extensions are highly recommended.

### Markdown: All in One

**Markdown: All in One** is a productivity-focused extension that enhances the Markdown authoring experience.

#### Key Features

- Keyboard shortcuts for common Markdown syntax
  (headings, bold, italics, lists, code blocks)
- Auto-formatting and table alignment
- Markdown preview support
- Auto-generation of Table of Contents
- Smart list continuation

#### Why it matters

This extension helps you write Markdown faster without memorizing syntax or breaking flow — ideal for long documentation sessions.

---

### MarkdownLint

MarkdownLint is a linter for Markdown files.

#### What it does

- Enforces consistent Markdown style
- Detects formatting issues such as:
- Incorrect heading order
- Missing blank lines
- Inconsistent list indentation
- Trailing spaces
- Highlights problems directly in the editor

#### Why it matters

MarkdownLint helps maintain **clean, readable, and standardized documentation,** especially in team environments or public repositories.

> Think of MarkdownLint as ESLint for Markdown.

---

### Markdown: Productivity vs Quality

| Extension            | Purpose            | Focus Area   |
| -------------------- | ------------------ | ------------ |
| Markdown: All in One | Writing assistance | Speed & ease |
| MarkdownLint         | Style enforcement  | Consistency  |

<!-- markdownlint-disable-next-line MD036 -->

#### 👉 Best practice: Use both together

- One improves how fast you write
- The other improves how clean you write

### Source Reference

📘 Reference Documentation

The core Markdown syntax and examples in this document are adapted from the official [Markdown Guide](https://www.markdownguide.org):  
*<https://www.markdownguide.org>*  
The Markdown Guide is a widely trusted community resource that documents both ***Basic*** and ***Extended*** Markdown syntax.
