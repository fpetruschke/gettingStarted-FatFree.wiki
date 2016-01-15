# Welcome to the "gettingStarted-FatFree"-Project!


The project is meant to be tutorial-like.

You can **either** read the "README.md" for creating this project on your own from scratch.

**Or** you can read the "How to deploy"-chapter below and get to know how you can run this project locally.

----

# How to deploy

## Requirements

First of all, please make sure you have the following up and running:

- php 5.6
- git
- mysql
- composer
- apache

## Deploying steps

1. Execute `git clone ssh https://github.com/fpetruschke/gettingStarted-FatFree.git` in your terminal
2. Change into the "gettingStarted-FatFree" directory and execute `composer require bcosca/fatfree`
3. Execute `composer update`
4. Check if your apache root dir is set correctly and therefore see `sudo nano /etc/apache2/conf` _(If you had to make any changes, you have to restart apache with `sudo service apache2 restart`)_
5. Check if the rewrite.load apache mod is enabled. Execute `ll /etc/apache2/mods-enabled/ | grep 'rewrite.load` _(If it's not appearing it's not enabled; you have to enable it with `sudo a2enmod rewrite` and restart apache afterwards!)_
6. Execute `sudo chmod -R 777 /path/to/your/project/dir/of/gettingStarted-FatFree/`
7. Create a database/schema with the exact name "gettingStartet" and the default collation "utf8_general_ci"
8. Create a database user with the exact name "gSAdmin" and the exact password "1gettingstarted!"
9. Give full access to that user for the created database "gettingStartet" _(also set "Limit to Host Matching" to "localhost")_
10. Execute the following MySQL-script:

```SQL

CREATE TABLE `gettingStarted`.`messages` (
    `id` INT NOT NULL AUTO_INCREMENT,
    `type` INT NOT NULL,
    `message` VARCHAR(255) NOT NULL,
    PRIMARY KEY (`id`));
  
  CREATE TABLE `gettingStarted`.`message_types` (
    `id` INT NOT NULL AUTO_INCREMENT,
    `shorttitle` VARCHAR(45) NOT NULL,
    `title` VARCHAR(255) NOT NULL,
    PRIMARY KEY (`id`));
    
  ALTER TABLE `gettingStarted`.`messages` 
  ADD INDEX `fk_type_idx` (`type` ASC);
  ALTER TABLE `gettingStarted`.`messages` 
  ADD CONSTRAINT `fk_type`
    FOREIGN KEY (`type`)
    REFERENCES `gettingStarted`.`message_types` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE;

INSERT INTO `gettingStarted`.`message_types` (`shorttitle`, `title`) VALUES ('INF', 'Information');
INSERT INTO `gettingStarted`.`message_types` (`shorttitle`, `title`) VALUES ('ERR', 'Error');
INSERT INTO `gettingStarted`.`message_types` (`shorttitle`, `title`) VALUES ('PROC', 'Process');
INSERT INTO `gettingStarted`.`message_types` (`shorttitle`, `title`) VALUES ('WARN', 'Warning');

INSERT INTO `gettingStarted`.`messages` (`type`, `message`) VALUES ('1', 'This is an Information. Please note this information.');
INSERT INTO `gettingStarted`.`messages` (`type`, `message`) VALUES ('2', 'This is an Error. The application threw an error.');
INSERT INTO `gettingStarted`.`messages` (`type`, `message`) VALUES ('3', 'This is a Process. The application processes something.');
INSERT INTO `gettingStarted`.`messages` (`type`, `message`) VALUES ('4', 'This is a Warning. The application might crash.');

CREATE TABLE `gettingStarted`.`users` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `username` VARCHAR(180) NOT NULL,
  `password` VARCHAR(255) NOT NULL,
  `role` VARCHAR(45) NOT NULL DEFAULT 'USER',
  `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`));

INSERT INTO `gettingStarted`.`users` (`username`, `password`) VALUES ('user', '$2y$10$1fTgBrbF4Ll5CGTlHh9f5OkuMVD0mjFS2IAkmX84Lp7uS7xwfTboG');

```

## Availability

Open your preferred browser and go to [http://localhost/gettingStarted-FatFree/](http://localhost/gettingStarted-FatFree/)

# Contributing

If anyone wants to help improving this tutorial-project - I'd appreciate it.

I will create some guidelines for making workflows clear and simple.

Every advise is welcome.

Example:

| topic                |                                                                    |
| -------------------- | ------------------------------------------------------------------ |
| opening Issues       | naming convention: title has to begin with gsFF-000 - where the 000 stand for the ticket number |
| creating pull request | must contain "fixes gsFF-XXX" at the end! |


-----