This templating system offers fifteen blocks - reusable layout elements you can insert your own content into and place in any order. You can use as many or as few as you like.

Hero
===

A tall section with 

```
    <Hero
      headline="The Future of Online Gaming"
      strapline="Varius World Tech ICO"
      mainCtaLink="#"
      mainCtaText="Buy tokens"
      secondaryCtaLink="#"
      secondaryCtaText="Whitepaper"

      >
        <img className="animated-ring" src={animatedRing}/>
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