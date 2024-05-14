Currently, multiplayer has to be unmatched because the matchmaking system truly isn't ready enough yet. We still have to find a reliable tunneling solution which the options below do not represent. We are currently working on a custom tunneling solution which will be used in our future titles and installed inside the AudiFrag launcher.

If you use a reverse proxy tunnel, please point your tunnel towards port 5029, the default GZDoom port, or any custom port you have set if you have started the game from the command line.

# Caveats of AudiFrag multiplayer
- As AudiFrag relies on GZDoom and not Zandronum for graphical reasons, it is impossible to join a match whilst it is being played and thus currently impossible to rejoin a match.
- You have to consider whether you are playing on LAN/VPN tunnel or over the Internet/reverse proxy tunnel. In case of a VPN being used, like Hamachi or ZeroTier, or simply playing on a local area network, prefer using netmode 0, or peer-to-peer, for faster communications. In case of a reverse proxy, like ngrok or PlayIt.GG, or via port forwarding, imperatively use netmode 1, or packet server, which has to be used as it creates a central server. 

# Connection methods
## LAN
Connecting to a game over LAN works relatively well and is simple to put in place.

## Hamachi
This method has been tested and is efficient, but is quite risky if you're playing with random people.

## ngrok
This method has been tested and is the least stable one. It sometimes work, and sometimes doesn't. 

## PlayIt.GG
This method has been tested and is the current best method. It is stable, simple, efficient, and rather secure as, contrary to Hamachi, you only give access to one port. 