# I’m Ahwan.

I build storage engines, databases, and backend tools because I like understanding what happens underneath an application.

[Visit my portfolio](https://ahwan-portfolio.web.app/)

## Featured projects

### [Snapshot & Rollback Engine](https://github.com/ZeSkolo/lightweight-snapshot-engine)

A Linux storage engine I wrote in C. Each write appends a new block. Taking a snapshot saves a map of block locations, and rolling back restores that map.

### [Mini Database Engine](https://github.com/ZeSkolo/mini-database-engine)

A database I built in Python. Follow a SQL query through the parser and a B+ tree down to the 4 KB pages that hold the rows on disk.

### [Conflict-Free Booking](https://github.com/ZeSkolo/conflict-free-booking)

What happens when two people try to book the same room at the same time? This planner checks for overlaps and saves each reservation in one SQLite transaction, so only one booking goes through.
