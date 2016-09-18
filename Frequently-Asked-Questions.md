# Frequently Asked Questions

## Is Cowrie secure?

Cowrie is written in Python, and doesn't call any external software, so it's probably somewhat secure.

However, Cowrie has not had any real security audit done on it, and it's definitely vulnerable to some DoS attacks, as there are no limits on how many people can connect to it, or how many files they can download.

It's my recommendation to run Cowrie on a dedicated well firewalled Virtual Machine as the non-root user.