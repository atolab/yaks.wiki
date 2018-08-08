# YAKS Architecture

The high-level YAKS architecture is depicted below. As it can be seen from this picture, YAKS has a modular architecture with respect to frond-end, back-end, transport as well as security. 

![YAKS Architecture](https://atolab.github.io/yaks-web/public/img/yaks-detailed-arch.png)

This architecture ensure that YAKS can support an open-ended number of back-end technologies for storing data as well as allow access through an open ended number of front-ends. Likewise, for what concerns security, ensuring that authentication, access control, and crypto are delegated to plug-ins, allows for supporting different underlying technologies, some of which will be third party.