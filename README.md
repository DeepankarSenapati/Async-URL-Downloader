# Async URL Downloader - Three Programming Paradigms

This project demonstrates three different approaches to downloading multiple URLs, showcasing the evolution from synchronous to asynchronous programming paradigms.

## 📁 Files Overview

### 1. `Blocking_version_(slow).py` - Synchronous Programming
**Paradigm**: Synchronous/Blocking Programming  
**Time Complexity**: O(n) where n = number of URLs  
**Execution Time**: ~6 seconds (2 seconds × 3 URLs)

**Theory & Implementation**:
- Uses the `requests` library for HTTP requests
- Executes operations sequentially - one after another
- Each `requests.get()` call blocks the entire program until completion
- Simple and predictable execution flow
- Best for: Simple scripts, debugging, when order matters

**Code Flow**:
```python
for url in URLS:
    download(url)  # Blocks here until complete
```

**Pros**: 
- Simple to understand and debug
- Predictable execution order
- No concurrency issues

**Cons**: 
- Inefficient for I/O-bound operations
- Wastes time waiting for network responses
- Poor scalability

---

### 2. `Threaded_version_(faster, parallel).py` - Concurrent Programming
**Paradigm**: Threading/Concurrent Programming  
**Time Complexity**: O(1) for I/O-bound tasks  
**Execution Time**: ~2 seconds (all URLs in parallel)

**Theory & Implementation**:
- Uses Python's `threading` module
- Creates separate threads of execution for each URL
- True parallelism - multiple threads run simultaneously
- Each thread operates independently
- Uses `thread.join()` to wait for all threads to complete

**Code Flow**:
```python
threads = [threading.Thread(target=download, args=(u,)) for u in URLS]
[t.start() for t in threads]  # Start all threads
[t.join() for t in threads]   # Wait for completion
```

**Pros**: 
- Faster execution for I/O-bound tasks
- True parallelism
- Good for CPU-bound tasks

**Cons**: 
- Thread overhead and memory usage
- Potential race conditions
- Limited scalability (thread explosion)
- Complex debugging

---

### 3. `Asyncio+aiohttp(cleaner, scalable).py` - Asynchronous Programming
**Paradigm**: Asynchronous Programming with Event Loop  
**Time Complexity**: O(1) for I/O-bound tasks  
**Execution Time**: ~2 seconds (cooperative multitasking)

**Theory & Implementation**:
- Uses `asyncio` and `aiohttp` libraries
- Single-threaded with cooperative multitasking
- Event loop manages coroutines
- Coroutines yield control with `await` keyword
- No blocking operations - efficient context switching

**Key Concepts**:
- **Event Loop**: Single-threaded scheduler that manages coroutines
- **Coroutines**: Functions defined with `async def` that can be paused/resumed
- **Await**: Yields control back to event loop
- **Cooperative Multitasking**: Tasks voluntarily give up control

**Code Flow**:
```python
async with aiohttp.ClientSession() as session:
    tasks = [download(session, url) for url in URLS]
    await asyncio.gather(*tasks)  # Run all coroutines concurrently
```

**Pros**: 
- Highly scalable (thousands of concurrent operations)
- Lower memory overhead than threads
- No race conditions (single-threaded)
- Excellent for I/O-bound applications
- Modern Python best practice

**Cons**: 
- Requires async-aware libraries
- More complex for beginners
- Not ideal for CPU-bound tasks

---

## 🚀 Performance Comparison

| Approach | Execution Time | Scalability | Complexity | Best Use Case |
|----------|---------------|-------------|------------|---------------|
| Synchronous | ~6 seconds | Poor | Low | Simple scripts, debugging |
| Threading | ~2 seconds | Medium | Medium | CPU-bound tasks |
| Asyncio | ~2 seconds | Excellent | High | I/O-bound applications |

---

## 🛠️ Installation & Usage

### Prerequisites
```bash
pip install requests aiohttp
```

### Running the Examples

1. **Synchronous Version**:
```bash
python "Blocking_version_(slow).py"
```

2. **Threading Version**:
```bash
python "Threaded_version_(faster, parallel).py"
```

3. **Asyncio Version**:
```bash
python "Asyncio+aiohttp(cleaner, scalable).py"
```

---

## 🎯 When to Use Each Approach

### Use Synchronous When:
- Building simple scripts or prototypes
- Order of execution matters
- Debugging complex logic
- Working with small datasets

### Use Threading When:
- CPU-bound tasks that can benefit from parallelism
- Working with legacy synchronous code
- Need true parallelism
- Limited number of concurrent operations

### Use Asyncio When:
- Building web applications or APIs
- Handling many concurrent I/O operations
- Working with modern Python frameworks (FastAPI, etc.)
- Need high scalability and performance

---

## 📚 Learning Resources

- [Python Threading Documentation](https://docs.python.org/3/library/threading.html)
- [Asyncio Documentation](https://docs.python.org/3/library/asyncio.html)
- [aiohttp Documentation](https://docs.aiohttp.org/)
- [Concurrency vs Parallelism](https://realpython.com/python-concurrency/)

---

## 🔧 Customization

You can modify the `URLS` list in any file to test with different endpoints:
```python
URLS = [
    "https://httpbin.org/delay/1",
    "https://httpbin.org/delay/3", 
    "https://jsonplaceholder.typicode.com/posts/1",
    # Add your own URLs here
]
```

**Note**: The `httpbin.org/delay/N` endpoints simulate network delays for testing purposes.