You must install the [vim-surround](https://github.com/tpope/vim-surround) to apply the tricks.
Also need to make sure that you are on the `normal` mode before you try.

```
    Vim
    Hello world
```

Put the cursor at the Vim, any word, then type `ysw` + `<h1>`. This will surround the text into `h1` element.
Then cursor on the `Hello world` press `V` + `S` + `<span> will surround the paragraph into `span` element.

```html
   <h1>Vim</h1>
   <span>Hello world</span>
```

Press `V` then go to next line until you select the whole line. Press `S` + `<header>`. This will contain
all of the elements inside teh `header` element

```html
   <header>
     <h1>Vim</h1>
     <span>Hello world</span>
   </header>
```

Move the cursor at `<span>` then press `cst` + `<p>`, will change from `span` into `p`.

```html
   <header>
     <h1>Vim</h1>
     <p>Hello world</p>
   </header>
```

Cursor at the `<p>` then pressing `dit` will delete the content. Alternatively,
you can use `cit` to write immediately. Change the content into `A clever boy`.

```html
   <header>
     <h1>Vim</h1>
     <p>A clever boy</p>
   </header>
```

Cursor at the `<header>` then press `vat` to visually select the element and its content.
`vit` will select its content but not the parent element.
Then press `S` + `<article>` will surround the elements by the `article`.

```html
  <article>
     <header>
       <h1>Vim</h1>
       <p>A clever boy</p>
     </header>
  </article>
```

Place the cursor at the `header` element or any line as long the cursor is not placed
on other element, then press `dst`, this will delete the `header`. 

```html
  <article>
      <h1>Vim</h1>
      <p>A clever boy</p>
  </article>
```


#### Resources
- [vim surround](https://github.com/tpope/vim-surround)
- [Vim, changing a tag around a word in HTML mode](https://medium.com/@FrancoPasut/vim-changing-a-tag-around-a-world-in-html-mode-155b3c424d5f#:~:text=In%20Vim%20HTML%20mode%20if,by%20the%20specific%20desired%20tag.)
- [Vim: surround a list of sentences with HTML tags](https://medium.com/@FrancoPasut/vim-surround-a-list-of-sentences-with-tags-1ce08b8c1ce2)