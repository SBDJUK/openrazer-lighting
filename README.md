# openrazer-lighting

Simple shell script to set keyboard illumination on startup.

My Razer Huntsman v3 Pro is always off at boot until the openrazer daemon starts after login. I added this simple service to make it light up at boot, so I can see to log in!

    sudo cp openrazer-lighting /usr/local/bin
    sudo cp openrazer-lighting.service /etc/systemd/system
    sudo systemctl daemon-reload
    sudo systemctl enable openrazer-lighting
