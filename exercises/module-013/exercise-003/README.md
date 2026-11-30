# Exercise 3 - Channels: sending and receiving

A task gets a copy of the values it uses, so tasks cannot share a variable. They communicate through a **channel**: a queue where some tasks `send` values and others `receive` them. `receive()` gives `Some(value)`, or `None` once the channel is closed and empty.

Write a program with a channel of strings with capacity `2`:

- A producer task sends `'first'`, `'second'` and `'third'`, printing each one, then closes the channel.
- A consumer task receives until the channel is closed, printing each value.

Expected output (the order may interleave differently):

```
sending first
sending second
sending third
received first
received second
received third
done
```

Then, try removing `messages.close()`. What happens, and why?
