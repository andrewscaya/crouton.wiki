    # This is NOT tested!
    # run this once in chroot / ubuntu to install and set basic awesome configuration

    sudo apt-get install awesome
    echo "exec awesome" > ~/.xinitrc
    mkdir -p ~/.config/awesome
    cp -r /etc/xdg/awesome/* ~/.config/awesome/
    echo "alias startawesome='sudo enter-chroot xinit'" >> ~/.bashrc



