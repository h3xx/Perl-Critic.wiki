# Test of Markdown TOC bug

The bug can be seen in the Wiki representation of the Table of Contents for
this page: [wiki/README](/h3xx/test-gitea-bug/wiki/README).

:eyes: --->

Steps have been taken to assure these bugs exist in every header regardless of
level.

# Non-Passing

## this\_header\_has\_underscores
```markdown
## this\_header\_has\_underscores
```

## this\\header\\has\\double-backslashes
```markdown
## this\\header\\has\\double-backslashes
```

## this header contains a :eyes: shortcode emoji
```markdown
## this header contains a :eyes: shortcode emoji
```

## this header contains an HTML character class &amp;
```markdown
## this header contains an HTML character class &amp;
```

# Passing

## this header has [a link](https://example.com)
```markdown
## this header has [a link](https://example.com)
```

## this header contains a URL https://example.com
```markdown
## this header contains a URL https://example.com
```

# Not sure

## this header has `code()`
```markdown
## this header has `code()`
```

## this header has <tt>HTML code()</tt>
```markdown
## this header has <tt>HTML code()</tt>
```

## this _header_ has *italics*
```markdown
## this _header_ has *italics*
```

## this header has <i>HTML italic</i>
```markdown
## this header has <i>HTML italic</i>
```

## this __header__ has **bold**
```markdown
## this __header__ has **bold**
```

## this header has <b>HTML bold</b>
```markdown
## this header has <b>HTML bold</b>
```

## this header has ~~strikethru~~
```markdown
## this header has ~~strikethru~~
```