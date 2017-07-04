## Reasons

Currently writing a highlighter for devtools is not straight forward, it's hard to understand at glance, and it has a lot of boilerplate code. This new approach is intended to solve those issues.

## Building the DOM

Any highlighter needs a DOM to inject in the anonymous content. Currently this is done in the constructor via `CanvasFrameAnonymousContentHelper`, that takes a `nodeBuilder` function as argument:

```js
function MeasuringToolHighlighter(highlighterEnv) {
  this.env = highlighterEnv;
  this.markup = new CanvasFrameAnonymousContentHelper(highlighterEnv,
    this._buildMarkup.bind(this));
  /* ... */
}

MeasuringToolHighlighter.prototype = {
  typeName: "MeasuringToolHighlighter",

  ID_CLASS_PREFIX: "measuring-tool-highlighter-",

  _buildMarkup() {
    /* ...*/
  },

  getElement(id) {
    return this.markup.getElement(this.ID_CLASS_PREFIX + id);
  },
}
```

We can encapsulate that, plus we should remove both `typeName` and `ID_CLASS_PREFIX`, since they're a repetition of the class' name; and the `CanvasFrameAnonymousContentHelper` should be aware of any prefix so that we do not have repeat `getElement` in the highlighter itself, but use directly `this.markup.getElement(id)`.

That's how the highlighter looks with the new approach:

```js
class MeasuringToolHighlighter extends BaseHighlighter {
  constructor(env) {
    super(env);
  }

  build() {
    /* ... */
  }
}
```

### The `nodeBuilder`

This is how the current `nodeBuilder` for the measuring tool looks like:

```js
 _buildMarkup() {
    let prefix = this.ID_CLASS_PREFIX;
    let { window } = this.env;

    let container = createNode(window, {
      attributes: {"class": "highlighter-container"}
    });

    let root = createNode(window, {
      parent: container,
      attributes: {
        "id": "root",
        "class": "root",
        "hidden": "true",
      },
      prefix
    });

    let svg = createSVGNode(window, {
      nodeType: "svg",
      parent: root,
      attributes: {
        id: "elements",
        "class": "elements",
        width: "100%",
        height: "100%",
      },
      prefix
    });

    createNode(window, {
      nodeType: "label",
      attributes: {
        id: "label-size",
        "class": "label-size",
        "hidden": "true"
      },
      parent: root,
      prefix
    });

    createNode(window, {
      nodeType: "label",
      attributes: {
        id: "label-position",
        "class": "label-position",
        "hidden": "true"
      },
      parent: root,
      prefix
    });

    // Creating a <g> element in order to group all the paths below, that
    // together represent the measuring tool; so that would be easier move them
    // around
    let g = createSVGNode(window, {
      nodeType: "g",
      attributes: {
        id: "tool",
      },
      parent: svg,
      prefix
    });

    createSVGNode(window, {
      nodeType: "path",
      attributes: {
        id: "box-path"
      },
      parent: g,
      prefix
    });

    createSVGNode(window, {
      nodeType: "path",
      attributes: {
        id: "diagonal-path"
      },
      parent: g,
      prefix
    });

    for (let side of SIDES) {
      createSVGNode(window, {
        nodeType: "line",
        parent: svg,
        attributes: {
          "class": `guide-${side}`,
          id: `guide-${side}`,
          hidden: "true"
        },
        prefix
      });
    }

    return container;
  }
```

It's hard to grasp the markup structure looking at this code; and the measuring tool is one of the simplest highlighter we have. That's why we usually duplicate the DOM structure in the highlighter's comment. We should avoid that, the markup should be easy to understand at glance.

That's how the highlighter's `nodeBuilder` looks with the new approach:

```js
  build({div, label, svg, g, path, line}) {
    return div("#root.root", {"hidden": "true"},
          svg("#elements.elements", {
            "width": "100%",
            "height": "100%"
          },
            g("#tool",
              path("#box-path"),
              path("#diagonal-path")
            ),
            line("#guide-top.guide-top", {"hidden": "true"}),
            line("#guide-right.guide-right", {"hidden": "true"}),
            line("#guide-bottom.guide-bottom", {"hidden": "true"}),
            line("#guide-left.guide-left", {"hidden": "true"}),
          ),
          label("#label-size.label-size", {"hidden": "true"}),
          label("#label-position.label-position", {"hidden": "true"})
      );
  }
```

It's more declarative, not only the function's body but the arguments' list: we can already understand which elements are used before we're actually looking at the code.
This `nodeBuilder` uses a [hyperscript-like API](https://github.com/hyperhype/hyperscript/issues/66) created by scratch to meets our needs (React also [suggest](https://facebook.github.io/react/docs/react-without-jsx.html) to use something as hyperscript if JSX can not be used).

## Page events

The highlighters usually needs to add listeners to the page's target. That is currently done manually in a bunch of several ways. For example:

```js
function MyHighlighter() {
  /* ... */
  this.onPageHide = this.onPageHide.bind(this);
  this.onScroll = this.onScroll.bind(this);

  let { pageListenerTarget } = highlighterEnv;
  pageListenerTarget.addEventListener("pagehide", this.onPageHide);
  pageListenerTarget.addEventListener("scroll", this.onScroll);
}

MyHighlighter.prototype = {
   onPageHide(event) {
     /* ... */
   }

   onScroll(event) {
     /* ... */
   }

   destroy() {
     let { pageListenerTarget } = this.highlighterEnv;
     pageListenerTarget.removeEventListener("pagehide", this);
     pageListenerTarget.removeEventListener("scroll", this);
   }
}
```

Or:


```js
function MyHighlighter() {
  /* ... */

  let { pageListenerTarget } = highlighterEnv;
  pageListenerTarget.addEventListener("pagehide", this);
  pageListenerTarget.addEventListener("scroll", this);
}

MyHighlighter.prototype = {
   handleEvent(event) {
     switch(event.type) {
       case "pagehide":
         /* ... */
         break;
       case "scroll":
         /* ... */
         break;
     }
   }

   destroy() {
     let { pageListenerTarget } = this.highlighterEnv;
     pageListenerTarget.removeEventListener("pagehide", this);
     pageListenerTarget.removeEventListener("scroll", this);
   }
}
```

The second approach has the advantages to avoid the binding for every functions, however in both we're still repeating ourselves; it's also easy to makes and error and because a typo don't remove an event handler added previously.
For the new API I have three proposals so far:

### Proposal n. 1: Inference

The highlighter's class automatically understand which methods are events, and add them to the page. With the same logic, they're removed once the highlighter is destroyed:

```js
class MyHighlighter extends BaseHighlighter {
  constructor(env) {
    super(env);
  }

  onPageHide(event) {
   /* ... */
  }

  onScroll(event) {
   /* ... */
  }

  destroy() {
    super.destroy();
  }
}
```
#### Pros
1. It looks like the current approach, without the repetition.
2. The event handlers are part of the class' definition, so it's natural calls `this` inside to access to the highlighter's instance.
3. That's by far the more concise API of the three.

#### Cons
1. It could be too automagical.
2. Methods as `onWillNavigate` will be added to the page's target too.
3. The method's name are automatically converted in event's name, there could be edge cases to maybe handled specifically.

### Possible solutions for the cons:

1. In case it looks like too automagical, could be more explicit calling a `this.setPageListeners()` in the constructor.
2. `onWillNavigate` and similar could be renamed to avoid to match the event's pattern, e.g. `tabOnWillNavigate`.
As alternative, we could have a prefix for the page's target events as `onPageTargetScroll` but it becomes longer and redundant (e.g. `onPageTargetPageHide`).
3. Add the exception manually in the conversion logic.

### Proposal n. 2: descriptor

A static method for the highlighter's class is called after the class' definition, passing a descriptor object with the events:

```js
class MyHighlighter extends BaseHighlighter {
  constructor(env) {
    super(env);
  }

  destroy() {
    super.destroy();
  }
}

MyHighlighter.definePageTargetListeners({
  "pagehide"(event) {
    /* .. */
  },

  "scroll"(event) {
    /* .. */
  }
});
```
#### Pros
1. The call to add the listeners to the page is explicit, no magic involved; we can have `onWillNavigate`.
2. The methods' name is exactly the event's name, no conversion.
3. Ideally, we could also have the same listener for multiple events:

```js
MyHighlighter.definePageTargetListeners({
  "pagehide, scroll"(event) {
    /* .. */
  }
});
```

4. Ideally, we could also set the `capture` phase:
```js
MyHighlighter.definePageTargetListeners({
  "pagehide[capture]"(event) {
    /* .. */
  },

  "scroll"(event) {
    /* .. */
  }
});
```

#### Cons
1. They're not part of the class' definition; so calling `this` inside the body could be misleading, even if it's the actual highlighter's instance.

### Possible solutions for the cons:

1. It's part of the approach, so no solution here. We just need to know (by docs and/or comments) that `this` is related to the highlighter's instance.

### Proposal n. 3: Annotation

The methods to add as page listeners are annotate as such:

```js
class MyHighlighter extends BaseHighlighter {
  constructor(env) {
    super(env);
  }

  [pageListener("pagehide")](event) {
    /* ... */
  }

  [pageListener("scroll")](event) {
    /* ... */
  }

  destroy() {
    super.destroy();
  }
}
```
#### Pros
1. The call to add the listeners to the page is explicit, no magic involved; we can have `onWillNavigate`.
2. The methods' name is exactly the event's name, no conversion.
3. The event handlers are part of the class' definition, so it's natural calls `this` inside to access to the highlighter's instance.
4. Ideally, we could also have the same listener for multiple events (without string manipulation):

```js
  /* ... */
  [pageListener(["pagehide", "scroll"])](event) {
    /* ... */
  }
}
```

5. Ideally, we could also set the `capture` phase (without string manipulation):

```js
  /* ... */
  [pageListener("pagehide", true])](event) {
    /* ... */
  }
}
```

### Cons
1. This is a kind of "new syntax" to get use to.
2. There is no such thing as annotation in JavaScript ([yet](https://github.com/wycats/javascript-decorators)), so I had to invent something to make this syntax working without build step. On the bright side, once we have decorators / annotation in ES, or we introduce a build step, this code will be easily portable:

```js
class MyHighlighter extends BaseHighlighter {
  /* set the capture phase */
  @pageListener(true)
  "pagehide"(event) {
    /* ... */
  }
}
```

## Final note

This new approach is the first step of the three I've in mind to makes the highlighter's infrastructure better. I've already a patch for the changes described above, plus it keep the legacy code working so we can update the highlighters incrementally.