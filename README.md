# get_next_line

Reading a line from a file descriptor, one call at a time — a 1337 Coding School project.

The function reads the text available on a file descriptor one line at a time until the end of the file. Mandatory and bonus versions are included (the bonus handles multiple file descriptors at once).

_Original project status recorded by the author: finished, result 125%._

## Files

```
get_next_line.c / .h            # mandatory part
get_next_line_utils.c
get_next_line_bonus.c / .h      # bonus part
get_next_line_utils_bonus.c
```

## Usage

Compile the `.c` files with your program and call `get_next_line(fd)` in a loop — each call returns the next line.

## About

A [1337 Coding School](https://1337.ma) (42 Network) project by Oussama Alaoui Chrifi.

## License

MIT — see [LICENSE](LICENSE).
