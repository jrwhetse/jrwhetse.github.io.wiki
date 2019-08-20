# Screen

You can use the screen tool which launches a terminal in a terminal. You can detach and reattach to terminal a even after system disconnects.

## Commands:

    # launch screen terminal
    screen

    # In the new terminal type, Run whatever command you want as a test
    test

    # detach from screen
    ctrl-a + ctrl-d

    # list all screen sessions
    screen -ls

    # reattach to session using session id returned from screen -r
    screen -r <session id>

## Example:

    # launch screen
    screen

    # run command
    scp <username>@<server>://<file> .

    # exit screen if you want
    ctrl-a + ctrl-d

    # list current screen sessions
    screen -ls
    There is a screen on:
        19211.pts-0.<server>      (Detached)
    1 Socket in /var/run/screen/S-root.

    # reattach
    screen -r 19211.pts-0.<server>

This solves 99% of your timeout problems without having to deal with systems configs.
