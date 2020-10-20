We use some tools to automatically check and format code, namely ESLint and
Prettier for JavaScript and TypeScript, and StyleLint for CSS and Sass CSS.

However, there are some checks these tools are not yet capable of performing,
which leads to some inconsistency in the source code as we try new approaches,
or different people contribute. These guidelines should act as the tie breaker
for such gray areas during code reviews.

> :rotating_light: We are aware the current code-base does not uphold many of
> these guidelines.
>
> As we redefine our approaches and the guidelines that follow, we refrain
> from changing the entire code-base at once as it will conflict with any
> in progress work.
>
> Instead, we use our best judgement to enforce the scouts rule of programming --
> leave the code better than you found it.

When in doubt, the automated checks in our CI configuration supersede these
guidelines, which supersede the Subvisual guides. When none of these resources
addresses an issue, it is left to the discretion of the developers and reviewers.


## TypeScript over JavaScript

**Whenever possible, use TypeScript.** There's no need to rush into changing the
whole codebase, but whatever is changed following #399 should be converted to
TypeScript.

> :warning: Configuration files must not use TypeScript since they run without any
> processing whatsoever.

**GOOD**
```
src/
\- components/
    |- Component1
    |   |- index.tsx
    |   |- types.d.ts
    |   \- Component1.module.css
    |- Component2
    |   |- index.tsx
    |   |- types.d.ts
    |   \- Component1.module.css
    \- Component3.tsx
```

**BAD**
```
src/
\- components/
    |- Component1
    |   |- index.jsx
    |   \- Component1.module.css
    |- Component2
    |   |- index.jsx
    |   \- Component1.module.css
    \- Component3.jsx
```

## Group files by their entity

Whenever a React component requires more than a single file, be they
sub-components, TypeScript type declarations, or styles, make sure to group
them on a folder with the component's name.

Same applies to utility functions or any other artifact. Make use of ES6
imports, which look for an `index` file if importing a directory.

**GOOD**
```
src/
\- components/
    |- Component1/
    |   |- index.tsx
    |   |- types.d.ts
    |   \- Component1.module.css
    |- Component2/
    |   |- index.tsx
    |   |- types.d.ts
    |   \- Component1.module.css
    \- Component3.tsx
```

**BAD**
```
src/
\- components/
    |- Component1.tsx
    |- Component1.d.ts
    |- Component1.module.css
    |- Component2.tsx
    |- Component2.d.ts
    |- Component2.module.css
    |- Component3.tsx
```

## Use .tsx/.jsx over .ts/js for JSX files

While some text editors use the same syntax rules for these files,
others are more strict and will not recognize JSX syntax in a non-JSX
file extension.

By using the proper file extension, not only do you make your intentions
pretty explicit, you also give room for other developers whose editor
might pick on using the "wrong" extension.

**GOOD**
```
src/
\- components/
    |- Component1/
    |   |- index.tsx
    |   |- types.d.ts
    |   \- Component1.module.css
    |- Component2/
    |   |- index.tsx
    |   |- types.d.ts
    |   \- Component1.module.css
    \- Component3.tsx
```

**BAD**
```
src/
\- components/
    |- Component1/
    |   |- index.ts
    |   |- types.d.ts
    |   \- Component1.module.css
    |- Component2/
    |   |- index.ts
    |   |- types.d.ts
    |   \- Component1.module.css
    \- Component3.ts
```


## Name files after what is defined

By convention, we name files after the main thing being defined in them.
With TypeScript/JavaScript files it's the `default` export. Even if it
does not have an explicit name in the file itself, in which case we name
the file as it is seen from the outside.

CSS module files are the exception due to the impact it has on the
generated CSS classes.


### Use PascalCase for React components

We use PascalCase for the names of the files and directories
that define a React component, as we do for the component itself.

**GOOD**
```
src/
\- components/
    |- Component1/
    |   |- index.tsx
    |   |- types.d.ts
    |   \- Component1.module.css
    |- Component2/
    |   |- index.tsx
    |   |- types.d.ts
    |   \- Component1.module.css
    \- Component3.tsx
```

**BAD**
```
src/
\- components/
    |- component1/
    |   |- index.tsx
    |   |- types.d.ts
    |   \- Component1.module.css
    |- another_component/
    |   |- index.tsx
    |   |- types.d.ts
    |   \- another_component.module.css
    \- component_3.tsx
```


### Use camelCase for everything else

we use camelCase for the names of the files and directories
that define things other than React components, as we do the exported
content.

**GOOD**
```
src/
\- utils/
    |- useHook1/
    |   |- index.ts
    |   |- types.d.ts
    \- useHook2.ts
```

**BAD**
```
src/
\- utils/
    |- use_hook1/
    |   |- index.ts
    |   |- types.d.ts
    \- use_hook_2.ts
```

### Always use the name of the component for CSS module files

When processing CSS module files the name of the file will be used
to name the module. If a CSS module file is named `index.module.css`
inside the component's directory, for instance, its classes will be
named `index-XXXXXX...`, in which case debugging styles becomes a
lot more frustrating.

Even when placed inside the component's directory, **use the full
name of the component** so the generated classes are easily
recognizable.

**GOOD**
```
src/
\- components/
    |- Component1
    |   |- index.tsx/
    |   |- types.d.ts
    |   \- Component1.module.css
    |- Component2/
    |   |- index.tsx
    |   |- types.d.ts
    |   \- Component1.module.css
    \- Component3.tsx
```

**BAD**
```
src/
\- components/
    |- Component1/
    |   |- index.tsx
    |   |- types.d.ts
    |   \- index.module.css
    |- Component2/
    |   |- index.tsx
    |   |- types.d.ts
    |   \- index.module.css
    \- Component3.tsx
```