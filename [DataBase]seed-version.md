

#### db EER diagram

![](https://cloud.githubusercontent.com/assets/7741862/13108212/08a4b0b2-d5b5-11e5-928a-8c40da489232.png)


#### CREATE code

* nextPerson
```mysql
CREATE TABLE IF NOT EXISTS `dbDeskProject`.`nextPerson` (
  `person_id` INT(11) NOT NULL AUTO_INCREMENT,
  `person_name` VARCHAR(255) NULL DEFAULT NULL,
  `person_nickname` VARCHAR(255) NULL DEFAULT NULL,
  `person_password` VARCHAR(255) NULL DEFAULT NULL,
  PRIMARY KEY (`person_id`))
ENGINE = InnoDB
AUTO_INCREMENT = 14
DEFAULT CHARACTER SET = utf8
```

* nextDesk
```mysql
CREATE TABLE IF NOT EXISTS `dbDeskProject`.`nextDesk` (
  `desk_id` INT(11) NOT NULL AUTO_INCREMENT,
  `desk_title` VARCHAR(255) NULL DEFAULT NULL,
  `desk_img` BLOB NULL DEFAULT NULL,
  `desk_upload_date` DATETIME NULL DEFAULT NULL,
  `desk_file_path` VARCHAR(255) NOT NULL,
  `owner_id` INT(11) NOT NULL,
  PRIMARY KEY (`desk_id`),
  INDEX `fk_PerOrders` (`owner_id` ASC),
  CONSTRAINT `fk_PerOrders`
    FOREIGN KEY (`owner_id`)
    REFERENCES `dbDeskProject`.`nextPerson` (`person_id`))
ENGINE = InnoDB
AUTO_INCREMENT = 10
DEFAULT CHARACTER SET = utf8
```

* deskComment
```mysql
CREATE TABLE IF NOT EXISTS `dbDeskProject`.`deskComment` (
  `comment_id` INT(11) NOT NULL AUTO_INCREMENT,
  `comment_contents` VARCHAR(255) NOT NULL,
  `comment_date` DATETIME NULL DEFAULT NULL,
  `desk_id` INT(11) NOT NULL,
  `writer_id` INT(11) NOT NULL,
  PRIMARY KEY (`comment_id`),
  INDEX `fk_desk` (`desk_id` ASC),
  INDEX `fk_writer` (`writer_id` ASC),
  CONSTRAINT `fk_desk`
    FOREIGN KEY (`desk_id`)
    REFERENCES `dbDeskProject`.`nextDesk` (`desk_id`),
  CONSTRAINT `fk_writer`
    FOREIGN KEY (`writer_id`)
    REFERENCES `dbDeskProject`.`nextPerson` (`person_id`))
ENGINE = InnoDB
AUTO_INCREMENT = 35
DEFAULT CHARACTER SET = utf8
```

* commentReply
```mysql
CREATE TABLE IF NOT EXISTS `dbDeskProject`.`commentReply` (
  `reply_id` INT(11) NOT NULL AUTO_INCREMENT,
  `reply_contents` VARCHAR(255) NULL DEFAULT NULL,
  `deskComment_comment_id` INT(11) NULL DEFAULT NULL,
  `nextPerson_person_id` INT(11) NULL DEFAULT NULL,
  PRIMARY KEY (`reply_id`),
  INDEX `fk_commentReply_deskComment1_idx` (`deskComment_comment_id` ASC),
  INDEX `fk_commentReply_nextPerson1_idx` (`nextPerson_person_id` ASC),
  CONSTRAINT `fk_commentReply_deskComment1`
    FOREIGN KEY (`deskComment_comment_id`)
    REFERENCES `dbDeskProject`.`deskComment` (`comment_id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_commentReply_nextPerson1`
    FOREIGN KEY (`nextPerson_person_id`)
    REFERENCES `dbDeskProject`.`nextPerson` (`person_id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB
AUTO_INCREMENT = 2
DEFAULT CHARACTER SET = utf8
```

* commentLike
```mysql
CREATE TABLE IF NOT EXISTS `dbDeskProject`.`commentLike` (
  `commentLike_id` INT(11) NOT NULL AUTO_INCREMENT,
  `deskComment_comment_id` INT(11) NULL DEFAULT NULL,
  `nextPerson_person_id` INT(11) NULL DEFAULT NULL,
  PRIMARY KEY (`commentLike_id`),
  INDEX `fk_commentLike_deskComment1_idx` (`deskComment_comment_id` ASC),
  INDEX `fk_commentLike_nextPerson1_idx` (`nextPerson_person_id` ASC),
  CONSTRAINT `fk_commentLike_deskComment1`
    FOREIGN KEY (`deskComment_comment_id`)
    REFERENCES `dbDeskProject`.`deskComment` (`comment_id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_commentLike_nextPerson1`
    FOREIGN KEY (`nextPerson_person_id`)
    REFERENCES `dbDeskProject`.`nextPerson` (`person_id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8
```

