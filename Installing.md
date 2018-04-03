# Setup in arch

    $> sudo pacman -S ruby ruby-rdoc

edit your shell profile and add

    PATH="$PATH:$(ruby -e 'print Gem.user_dir')"

next run

    $> sudo gem install jekyll bundler