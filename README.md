# What is Promise.all?

A concise guide to **`Promise.all()`**, covering what it does, how results are ordered, what happens when one promise fails, why it doesn't cancel the others, how `return` differs from `return await`, and how `Promise.race()` and `Promise.allSettled()` compare.

## 📄 Contents

This guide covers:

- What `Promise.all()` is
- Fetching several things together
- Result order and plain values
- When one promise fails (and `Promise.allSettled()`)
- Does it cancel the others?
- `return` vs `return await`
- What `Promise.race()` is
- A timeout pattern with `Promise.race()`
- `all` vs `allSettled` vs `race`
- Key takeaways

## 🧺 What is Promise.all?

`Promise.all()` takes an iterable of promises, usually an array, and returns a single promise.

- That promise fulfills when every input has fulfilled, with an array of their results.
- If any one of them rejects, it rejects immediately.

## 💡 Example: Fetching Together

Three independent tasks, and one place to use all three results:

```javascript
const fetchUser = () => Promise.resolve({ id: 1, name: "John" });
const fetchOrders = () =>
  new Promise((resolve) => setTimeout(() => resolve([101, 102]), 200));
const fetchProfile = () => Promise.resolve("active");

Promise.all([fetchUser(), fetchOrders(), fetchProfile()])
  .then(([user, orders, status]) => {
    console.log(user);
    console.log(orders);
    console.log(status);
  })
  .catch((error) => console.log("One request failed:", error));
```

Console output (after about 200 ms):

```
{ id: 1, name: 'John' }
[ 101, 102 ]
active
```

> The functions are called first, so all three are already running. `Promise.all` only waits.

## 🔢 Order Follows the Input

Results keep the input order, not the finishing order. Plain values are fine too:

```javascript
const slow = new Promise((resolve) => setTimeout(resolve, 300, "A"));
const fast = new Promise((resolve) => setTimeout(resolve, 100, "B"));

Promise.all([slow, fast, "C"]).then((values) => {
  console.log(values);
});
```

Console output:

```
[ 'A', 'B', 'C' ]
```

- `fast` finishes first, but its result stays in position 2.
- `"C"` is treated as a promise that is already fulfilled.

## ❌ When One Promise Fails

The whole call rejects at once, and the other results are lost:

```javascript
Promise.all([
  Promise.resolve("A"),
  Promise.reject(new Error("Request failed")),
  Promise.resolve("C"),
])
  .then((values) => console.log(values))
  .catch((error) => console.log(error.message));
```

Console output:

```
Request failed
```

Need every result, even the failures? Use `Promise.allSettled()`:

```javascript
Promise.allSettled([Promise.resolve("A"), Promise.reject(new Error("x"))])
  .then((results) => console.log(results.map((r) => r.status)));
// [ 'fulfilled', 'rejected' ]
```

## 🛑 Does It Cancel the Others?

**No.** `Promise.all()` only waits. When one promise rejects, it rejects right away, but the other operations keep running.

- A promise has no built-in cancel API.
- `fetch()` can be cancelled with an `AbortController`.
- For custom promises, use a flag or your own `cancel()`.

```javascript
const controller = new AbortController();
const { signal } = controller;

const requestA = fetch("/api/a", { signal });
const requestB = Promise.reject(new Error("Server error"));
const requestC = fetch("/api/c", { signal });

Promise.all([requestA, requestB, requestC])
  .then((results) => console.log(results))
  .catch((error) => {
    console.log("Promise.all rejected:", error.message);
    controller.abort(); // cancels the fetches still running
  });
```

> `Promise.all` is about aggregation, not cancellation. Abort the rest yourself.

## 🔁 return vs return await

Two async functions with a `try/catch` around the same rejection:

```javascript
async function withoutAwait() {
  try {
    return Promise.reject(new Error("Something failed"));
  } catch (error) {
    return "fallback"; // never runs
  }
}

async function withAwait() {
  try {
    return await Promise.reject(new Error("Something failed"));
  } catch (error) {
    return "fallback"; // runs
  }
}
```

- **`return promise`**: returns the promise without waiting. The rejection goes to the caller, and this `try/catch` never sees it.
- **`return await promise`**: waits for the promise first, so this `try/catch` can handle the error or clean up.

Calling both shows where the rejection ends up:

```javascript
withoutAwait().catch((e) => console.log("outside catch:", e.message));
withAwait().then((v) => console.log("withAwait result:", v));
```

Console output:

```
withAwait result: fallback
outside catch: Something failed
```

> Use `return await` inside `try/catch` (or `try/finally`) when you want to handle errors or clean up in the same function.

## 🏁 What is Promise.race?

`Promise.race()` settles as soon as the first input promise settles, with that outcome, fulfilled or rejected:

```javascript
const promise1 = new Promise((resolve) => setTimeout(resolve, 500, "one"));
const promise2 = new Promise((resolve) => setTimeout(resolve, 100, "two"));

Promise.race([promise1, promise2]).then((value) => {
  console.log(value); // "two", promise2 is faster
});
```

Console output:

```
two
```

### Race pattern: a timeout

Whichever finishes first wins, the data or the timer:

```javascript
const timeout = (ms) =>
  new Promise((_, reject) =>
    setTimeout(() => reject(new Error("Timeout")), ms)
  );

// fetchData() is any function that returns a Promise
Promise.race([fetchData(), timeout(3000)])
  .then((data) => console.log(data))
  .catch((error) => console.log(error.message));
```

- Data in under 3 seconds: `.then()` gets the data.
- Slower than that: the timeout rejects first, so `.catch()` prints `Timeout`.
- The slower promise isn't cancelled. It keeps running.

## ⚖️ all vs allSettled vs race

| Method | Settles when | Result |
| --- | --- | --- |
| **`Promise.all`** | Every input fulfills, or the first one rejects | An array of values in input order, or the first rejection reason |
| **`Promise.allSettled`** | Every input has settled | An array of status objects. It never rejects |
| **`Promise.race`** | The first input settles | That promise's value or reason |

## ✅ Key Takeaways

1. **Waits for all**: `Promise.all()` returns one promise that fulfills with an array of results once every input has fulfilled.
2. **Fail-fast**: it rejects as soon as any input rejects. For every result, use `Promise.allSettled()`.
3. **Same order**: results follow the input order, not the finishing order. Plain values are accepted.
4. **No cancellation**: it doesn't cancel the other work. Use `AbortController` or your own logic.
5. **`return await`**: inside `try/catch`, `return await` lets the `catch` block handle the rejection.
6. **`Promise.race`**: settles as soon as the first input settles. Great for timeouts.

## 📥 PDF

The complete guide is available in the PDFs below:

- **[What is Promise.all (English).pdf](./What_is_Promise_all.pdf)**
- **[What is Promise.all (Persian).pdf](./What_is_Promise_all_FA.pdf)**
