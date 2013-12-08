
# direnv + rvm can crash bash on OSX

Apple hasn't updated bash in a while and this combination triggers a bug.

Solution: `brew install bash`

For the full details: https://github.com/zimbatm/direnv/issues/81

It would be best to avoid the bug but we didn't reduce to a minimal case yet.