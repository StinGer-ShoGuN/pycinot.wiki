This is a quickstart page on how to install and use pycinot. It's a repeat of the README.

### Installation
```sh
 $ make
[...]
 $ cp -r dist/cinot ~/.local/lib/python3.X/site-packages
```

### Usage
```python
import cinot
import select

i = cinot.inot()
e = select.epoll()
# Ensure the file to watch exists; create it if needed.
open("watch", "a").close()
watched_fd = i.add_watch("WATCH", cinot.IN_MODIFY)
e.register(i.fd(), select.EPOLLIN | select.EPOLLET)
e.poll()
# ...
e.unregister(i.fd())
i.rm_watch(watched_fd)
```