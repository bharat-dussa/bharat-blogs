---
title: "When useCallback Made My App Slower (Yes, Really)"
seoTitle: "When useCallback Slows Down Your App"
seoDescription: "Learn how misuse of `useCallback` can slow down your app and discover the right way to optimize React performance"
datePublished: Fri Jan 23 2026 02:30:31 GMT+0000 (Coordinated Universal Time)
cuid: cmkq9k3q6000802l2ghrn8ep8
slug: when-usecallback-made-my-app-slower-yes-really
cover: https://cdn.hashnode.com/res/hashnode/image/upload/v1769086925679/7db903df-9ead-4bb2-ab7c-954431c8f8d1.png
ogImage: https://cdn.hashnode.com/res/hashnode/image/upload/v1769087025922/52ffb46f-8605-4334-82f9-15c44201eea8.png
tags: javascript, react-native, reactjs, typescript, reacthooks

---

### **Many developers believe:**

> “Using `useCallback` = better performance”

That assumption **slowed down our app** in production.

  
This post explains:

* What we did wrong
    
* Why `useCallback` backfired
    
* How to use it correctly (without cargo-culting)
    

## The Context

We had:

* A medium-sized React screen
    
* Multiple child components
    
* Performance concerns raised during review
    

The “optimization” decision:

> “Let’s wrap all handlers in `useCallback`”

Sounds reasonable.  
It wasn’t.

## The Over-Optimized Code

```javascript
const handleSearch = useCallback(() => {
  setQuery(inputValue);
}, [inputValue]);

const handleSort = useCallback(() => {
  setSort(order);
}, [order]);

const handleFilter = useCallback(() => {
  setFilter(type);
}, [type]);
```

Every handler:

* Wrapped in `useCallback`
    
* Dependencies changing frequently
    
* Passed to **non-memoized children**
    

## What We Expected vs Reality

### We Expected

* Fewer re-renders
    
* Better performance
    
* Cleaner code
    

### What Actually Happened

* More memory usage
    
* Extra comparisons on every render
    
* No reduction in re-renders
    
* Slight slowdown on low-end devices
    

## Why This Happens

`useCallback` is **not free**.

Behind the scenes:

* React stores the function
    
* Compares dependency arrays
    
* Decides whether to reuse or recreate
    

If

* Dependencies change often  
    → function is recreated anyway
    

And if

* Child is **not memoized**  
    → reference stability gives **zero benefit**
    

You pay the cost  
without getting the benefit.

## The Real Rule of `useCallback`

> `useCallback` is for **reference stability**, not speed.

Use it **only when**:

* Passing functions to `React.memo` components
    
* Function is used in `useEffect` / `useMemo`
    
* Preventing unnecessary renders is **proven**
    

## The Correct Fix

We removed unnecessary callbacks:

```javascript
const handleSearch = () => {
  setQuery(inputValue);
};
```

And applied `useCallback` **only here**:

```javascript
const onSubmit = useCallback(() => {
  submitForm(data);
}, [data]);
```

**Why?**

* Passed to memoized child
    
* Dependency changes are rare
    
* Real render reduction observed
    

## How We Verified the Improvement

* React DevTools → Highlight updates
    
* Performance tab → fewer commits
    
* Lower memory usage
    
* Smoother interactions
    

**No guessing.  
Only measurement.**

## The Bigger Lesson

over optimisation is still a bug.  
  
Most performance issues come from:

* Architecture
    
* State placement
    
* Re-render chains
    

Not from missing hooks.

## Final Takeaway

❌ `useCallback` everywhere = bad  
✅ `useCallback` with intent = good

Before adding it, ask:

1. Is reference stability needed?
    
2. Is the child memoized?
    
3. Did I measure the issue?
    

If not → don’t add it.

  
If this helped you, I’m posting **daily real-world frontend bugs and fixes**.

👉 Follow for more.