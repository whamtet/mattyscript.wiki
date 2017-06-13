[Reagent](https://reagent-project.github.io/) is a beautiful way to write web apps, but even an advanced optimized hello world weighs in at 98kb gzipped and this grows quickly with your codebase.

Here we demonstrate a lightweight alternative based on [Mattyscript](https://github.com/whamtet/mattyscript) that retains most of the nice syntax without the overhead.  The code is available [here](https://github.com/whamtet/mattyscript-hello-world) and gzips to only 8kb.

The first step to making our app is to choose [Preact](https://preactjs.com/) as a lightweight alternative to [React](https://facebook.github.io/react/).  Preact defines a `Component` class that renders objects in the browser, so we subclass it to add a couple of extra features

```clojure
;state.cljs
(class ^:export UnmountingComponent Component
       (fn constructor [name]
         (super)
         (assert name "null name in UnmountingComponent constructor")
         (set! this.name name))
       (fn componentDidUnmount []
         (set! this.unmounted true)))
```

Our `UnmountingComponent` is just a component with an obligatory `name` field.  To copy Reagent's state management model we also define an atom

```clojure
;state.cljs
(class ^:export Atom
       (fn constructor [value]
         (set! this.state value)
         (set! this.components {}))
       (fn deref [component]
         (assert component.name "no name for component")
         (assoc this.components component.name component)
         this.state)
       (fn reset [new-value]
         (set! this.state new-value)
         (let [
                old-components this.components
                ]
           (set! this.components {})
           (doseq [k (Object.keys old-components)
                   :let [component (get old-components k)]
                   :when (not component.unmounted)]
             (assoc this.components k component)
             (component.setState component.state))))
       (fn update []
         (this.reset this.state))
       (fn swap [f & args]
         (this.reset (apply f this.state args))))
```

The `Atom` class defines a `deref` method that tracks all `UnmountingComponent` instances referencing its state.  Then when the `Atom` state is `reset` to a new value all the `UnmountingComponent` instances will be updated.  

In order to make our syntax prettier we augment these two classes with some macros.  `defcomponent` enables us to write `UnmountingComponent` subclasses that look like functions, while `invoke-component` is syntactic sugar for calling them like a function.  Here we replicate the `Reagent` Hello World example using our newly defined classes and macros

```clojure
;core.cljs
(def click-count (Atom. 0))
(def seconds-elapsed (Atom. 0))

(expand
  (defcomponent counting-component []
    [:div
     "The atom " [:code "click-count"] " has value: "
     @click-count ". "
     [:input {:type "button" :value "Click me!"
              :onClick #(click-count.swap inc)}]]))

(expand
  (defcomponent timer-component []
    [:div "Seconds Elapsed: " @seconds-elapsed]))

(window.setInterval #(seconds-elapsed.swap inc) 1000)

(expand
  (defcomponent app []
    [:div {}
     [:h3 {} "Welcome to my little app"]
     (expand (invoke-component counting-component "counter"))
     (expand (invoke-component timer-component "timer"))]))
```

See the [full demo](https://github.com/whamtet/mattyscript-hello-world) for more details.