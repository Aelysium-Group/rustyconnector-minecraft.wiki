Families are the backbone of RustyConnector.
They can be thought of as "server collections." Minecraft servers always have a "theme" and therefore they always belong to a family.
By grouping servers into families you are able to assign load balancers and family-wide whitelists!
Let's dive in!

## How do they work?
You configure your families in `config.yml` from there RustyConnector will create a custom config for your family in the `families` folder. This config will allow you to make further edits to your family!
If you remove a family from `config.yml` that family will no-longer be registered on RustyConnector and servers will no longer be able to register to it.