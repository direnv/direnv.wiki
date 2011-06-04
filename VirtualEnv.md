Here is how I use python's virtualenv in combination with direnv:

    if ! [ -d .direnv/virtualenv ]; then
      virtualenv --no-site-packages .direnv/virtualenv
    fi
    source .direnv/virtualenv/bin/activate