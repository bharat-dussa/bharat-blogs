---
title: "How Inline Functions Kill Performance in React"
seoTitle: "Boost React Performance: Avoid Inline Functions"
seoDescription: "Learn how inline functions can harm React performance and discover strategies to address re-renders and optimize your React applications"
datePublished: Sat Jan 24 2026 02:30:38 GMT+0000 (Coordinated Universal Time)
cuid: cmkrp037d000102l41o4xhdwn
slug: how-inline-functions-kill-performance-in-react
cover: https://cdn.hashnode.com/res/hashnode/image/upload/v1769104064886/d068004b-6ecb-4c1c-ac9e-eeffa01cd079.png
ogImage: https://cdn.hashnode.com/res/hashnode/image/upload/v1769104069539/683dcb60-b82a-4f7a-87cb-e475459a840e.png
tags: javascript, performance, react-native, reactjs, typescript, performance-optimization

---

Most of us write them daily:

```javascript
<button onClick={() => handleClick(id)}>Click</button>
```

But in a real app, this pattern quietly **destroys performance**.

**This post explains:**

* Why inline functions cause unnecessary re-renders ?
    
* When they actually matter ?
    
* How we fixed a real production issue ?
    

## The Production Issue

We noticed:

* Child components re-rendering on every parent update
    
* No state changes inside the child
    
* UI lag on low-end devices
    

Everything pointed to **wasted renders**.

## The Innocent-Looking Code

```javascript
function Parent({ items }) {
  return items.map(item => (
    <Child
      key={item.id}
      onSelect={() => selectItem(item.id)}
    />
  ));
}
```

Nothing looks wrong, right?

## What’s Actually Happening here ?

See, for every render:

* `() => selectItem(`[`item.id`](http://item.id)`)` creates a **new function**
    
* React sees a **new prop reference**
    
* `Child` re-renders
    
* Even if nothing else changed
    

Multiply this by:

* 100 items
    
* Frequent parent updates
    

**💥 Performance hit.**

## Why `React.memo` Didn’t Help

Even with:

```javascript
export default React.memo(Child);
```

It still re-rendered.

Why?

* Props are compared by **reference**
    
* New function ≠ old function
    
* Memoization fails
    

## The Fix (Correct Pattern)

### Move Logic Outside JSX

```javascript
const handleSelect = useCallback(
  (id) => {
    selectItem(id);
  },
  [selectItem]
);
```

```javascript
<Child
  key={item.id}
  onSelect={handleSelect}
  id={item.id}
/>
```

Now:

* Function reference is stable
    
* Props are equal
    
* `Child` does not re-render unnecessarily
    

## When Inline Functions Are Actually Fine

Inline functions are okay when:

* Component renders once
    
* No memoized children
    
* Lists are small
    
* Performance isn’t critical
    

Optimisation is **context-based**, not rule-based.

## How We Verified the Fix

* React DevTools → Highlight updates
    
* Child renders dropped significantly
    
* Smooth scrolling restored
    
* CPU usage reduced
    

## Final Takeaway

Inline functions are not evil.  
They are **expensive in the wrong place**.

> JSX convenience can hide performance costs.

Measure → fix → verify.

If this helped you, I’m posting **daily real-world frontend problems and fixes**.

👉 Follow for more.

LinkedIn: [https://www.linkedin.com/in/bharat-dussa/](https://www.linkedin.com/in/bharat-dussa/)

Github: [https://github.com/bharat-dussa](https://github.com/bharat-dussa)

Portfolio: [https://bharat-dussa.vercel.app/](https://bharat-dussa.vercel.app/)