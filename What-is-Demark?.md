Demark, as in demarcate, is a [markup](https://en.wikipedia.org/wiki/Markup_language) [meta-language](https://en.wikipedia.org/wiki/Metalanguage) like [XML](https://en.wikipedia.org/wiki/XML). Just as XML is extended to create other markup languages like [SVG](https://en.wikipedia.org/wiki/Scalable_Vector_Graphics), [RSS](https://en.wikipedia.org/wiki/RSS), and [Atom](https://en.wikipedia.org/wiki/Atom_(web_standard)), similarly Demark can also be extended to create other markup languages. Unlike XML, Demark is designed for readability and ease of writing. Demark syntax was inspired by [LaTeX](https://en.wikipedia.org/wiki/LaTeX).

## Our First Demark File

Let's start with some text. Open a text editor and paste the following text.

```demark
The Lord of the Rings is an epic high-fantasy novel
by English author and scholar J.R.R. Tolkien.
```

In Demark, we can demarcate text using curly brackets and tag the demarcated text with an identifier. For example, here's how we can emphasize text.

```demark
\emphasis{The Lord of the Rings} is an epic high-fantasy novel
by English author and scholar J.R.R. Tolkien.
```

Tags in Demark have no predefined semantic meaning. The reader can interpret the tag however they want. Nevertheless, authors should use descriptive tag names.

Now, suppose we want to link the text &ldquo;J.R.R. Tolkien&rdquo; to J.R.R. Tolkien's Wikipedia page. First, we add the URL of J.R.R. Tolkien's Wikipedia page to our text.

```demark
\emphasis{The Lord of the Rings} is an epic high-fantasy novel
by English author and scholar J.R.R. Tolkien, https://en.wikipedia.org/wiki/J._R._R._Tolkien.
```

Next, we markup both &ldquo;J.R.R. Tolkien&rdquo; and the URL of J.R.R. Tolkien's Wikipedia page.

```demark
\emphasis{The Lord of the Rings} is an epic high-fantasy novel
by English author and scholar \link{J.R.R. Tolkien}, \href{https://en.wikipedia.org/wiki/J._R._R._Tolkien}.
```

This works, but what if we want to denote that the `link` and `href` tags are related? Well, we can group them.

```demark
\emphasis{The Lord of the Rings} is an epic high-fantasy novel
by English author and scholar \link{J.R.R. Tolkien}~href{https://en.wikipedia.org/wiki/J._R._R._Tolkien}.
```

You can group as many tags as you want. The first tag name in a group must be preceded by `\` and every other tag name in the group must be preceded by `~`.

Note that on grouping the `link` and `href` tags we deleted the text between them. You can only have whitespace between tags in a group.

Moving on, tags in Demark can be nested. For example, we can nest all the text in a top-level tag group and give it a title.

```demark
\article{The Lord of the Rings}
~content{
\emphasis{The Lord of the Rings} is an epic high-fantasy novel
by English author and scholar \link{J.R.R. Tolkien}~href{https://en.wikipedia.org/wiki/J._R._R._Tolkien}.
}
```

Now, we finally have a valid Demark document. A valid Demark document must have exactly one top-level tag group, surrounded by only whitespace.

Next, we can add some meta data to our document. For example, we can add a bunch of categories that our article belongs to.

```demark
\article{The Lord of the Rings}
~category{Epic novels}
~category{High fantasy novels}
~category{English fantasy novels}
~content{
\emphasis{The Lord of the Rings} is an epic high-fantasy novel
by English author and scholar \link{J.R.R. Tolkien}~href{https://en.wikipedia.org/wiki/J._R._R._Tolkien}.
}
```

As you can see, tag names in a group can be repeated. This is useful when creating lists or association lists.

Finally, we can save our document as `the-lord-of-the-rings.dm`. Demark files are UTF-8 encoded plain text files with the extension `.dm`.

## Our Second Demark File

Let's create a second file to understand the advanced features of Demark. Open a text editor and paste the following text.

```demark
\content{
A hyperlink in Demark can be written as `\link{anchor text}~href{https://en.wikipedia.org/wiki/Anchor_text}`.
}
```

There's a problem with this Demark document. We want `\link{anchor text}~href{https://en.wikipedia.org/wiki/Anchor_text}` to be parsed literally. However, the Demark parser will treat it as a demarcated tag group. Hence, we need to escape the special characters in the text.

```demark
\content{
A hyperlink in Demark can be written as `\\link\{anchor text\}\~href\{https://en.wikipedia.org/wiki/Anchor_text\}`.
}
```

As you can see, we can escape special characters by prefixing them with `\`. However, if we have a lot of special characters in our text then escaping them all can be awkward. We can avoid escaping special characters by marking text as verbatim.

```demark
\content#{
A hyperlink in Demark can be written as `\link{anchor text}~href{https://en.wikipedia.org/wiki/Anchor_text}`.
#}
```

By prefixing curly brackets with `#` we can mark the text in between as verbatim. Verbatim text can't have nested tags, so use them only when required.

Note that verbatim text is just syntactic sugar for escaped text. The Demark parser converts both into the same abstract syntax tree.

Now, what if we wanted to nest verbatim text within verbatim text? The Demark parser ends verbatim text as soon as it sees `#}`. This would make it impossible to nest verbatim text within verbatim text. The inner `#}` would prematurely end the outer verbatim text.

To solve this problem, the Demark parser counts the number of `#` signs before `{` and ends the verbatim text as soon as it sees an equal number of `#` signs before `}`. Hence, we can nest verbatim text within verbatim text by adding more `#` signs to the outer verbatim text.

```demark
\content##{
A hyperlink in Demark can be written as `\link{anchor text}~href{https://en.wikipedia.org/wiki/Anchor_text}`.

The above line can be written in Demark by escaping the special characters.

    A hyperlink in Demark can be written as `\\link\{anchor text\}\~href\{https://en.wikipedia.org/wiki/Anchor_text\}`.

Or it can be written by marking the text as verbatim.

    \content#{
    A hyperlink in Demark can be written as `\link{anchor text}~href{https://en.wikipedia.org/wiki/Anchor_text}`.
    #}
##}
```

Note that `#` is also a special character. Hence, it too needs to be escaped if you want to use it literally.

```demark
\content##{
A hyperlink in Demark can be written as `\link{anchor text}~href{https://en.wikipedia.org/wiki/Anchor_text#Overview}`.

The above line can be written in Demark by escaping the special characters.

    A hyperlink in Demark can be written as `\\link\{anchor text\}\~href\{https://en.wikipedia.org/wiki/Anchor_text\#Overview\}`.

Or it can be written by marking the text as verbatim.

    \content#{
    A hyperlink in Demark can be written as `\link{anchor text}~href{https://en.wikipedia.org/wiki/Anchor_text#Overview}`.
    #}
##}
```

Finally, save this file as `advanced-features.dm`. You may have noticed that we wrote Markdown in our Demark document. Since Demark can contain any kind of text, we can embed Markdown in Demark to get the best of both worlds. The lightweight syntax of Markdown and the extensibility of Demark.
