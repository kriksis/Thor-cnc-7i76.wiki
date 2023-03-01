### Autologin
```
sudo nano /etc/lightdm/lightdm.conf
```
Page down until you get to [**Seat:***] and below that uncomment (**remove the #**) from:

`autologin-user=(add your username)`

`autologin-user-timeout=0`