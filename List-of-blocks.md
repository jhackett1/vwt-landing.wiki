This templating system offers fifteen blocks - reusable layout elements you can insert your own content into and place in any order. You can use as many or as few as you like.

Hero
===

A tall section intended to make a big impression. Goes best at the top of a page.

```
    <Hero
      headline="The Future of Online Gaming"
      strapline="Varius World Tech ICO"
      mainCtaLink="#"
      mainCtaText="Buy tokens"
      secondaryCtaLink="#"
      secondaryCtaText="Whitepaper"
      >
        <p>Insert your own HTML here</p>
    </Hero>
```

### Props
* **id** (string),
* **headline** (string, required),
* **strapline** (string),
* **mainCtaText** (string),
* **mainCtaLink** (string),
* **secondaryCtaText** (string),
* **secondaryCtaLink** (string),
* **background** (string)