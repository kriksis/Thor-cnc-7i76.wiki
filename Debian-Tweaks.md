### Autologin
```
sudo nano /etc/lightdm/lightdm.conf
```
Page down until you get to [**Seat:***] and below that uncomment (**remove the #**) from:

`autologin-user=(add your username)`

`autologin-user-timeout=0`

### Screen Blanking

- Uncheck Power Manager
- Add a new Startup Application with the following command:

`xset -dpms s off s noblank s 0 0 s noexpose`

