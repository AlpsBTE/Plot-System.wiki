A detail description of our MariaDB/MYSQL database structure. (It's not the best but it's honest work 👀)

## Players Table
Database Name: players

```
create table players
(
    uuid            varchar(36)   not null
        primary key,
    name            varchar(45)   not null,
    score           int default 0 not null,
    completedBuilds int default 0 not null,
    firstSlot       int           null,
    secondSlot      int           null,
    thirdSlot       int           null
);
```

## Plots Table
Database Name: plots

```
create table plots
(
    idplot        int auto_increment
        primary key,
    idcity        int                                                                            not null,
    mcCoordinates varchar(100)                                                                   not null,
    status        enum ('unclaimed', 'unfinished', 'unreviewed', 'complete') default 'unclaimed' not null,
    score         varchar(100)                                                                   null,
    uuidplayer    varchar(36)                                                                    null,
    iddifficulty  int                                                        default 1           not null,
    lastActivity  date                                                                           null,
    idreview      int                                                                            null,
    isPasted      tinyint                                                    default 0           not null
);
```

## City Projects Table
Database Name: cityProjects

```
create table cityProjects
(
    idcityProject int auto_increment
        primary key,
    name          varchar(45)                   not null,
    country       enum ('AT', 'CH', 'LI', 'IT') null,
    description   varchar(255)                  null,
    tags          varchar(45)                   null,
    visible       tinyint default 1             not null
);
```

## Reviews Table
Database Name: reviews

```
create table reviews
(
    id_review     int auto_increment
        primary key,
    uuid_reviewer varchar(36)                        not null,
    rating        varchar(36)                        not null,
    feedbackText  varchar(420) default 'No Feedback' null,
    isSent        tinyint      default 0             null
);
```

## Plot Difficulties Table
Database Name: difficulty

```
create table difficulties
(
    iddifficulty     int auto_increment
        primary key,
    name             varchar(45)      null,
    multiplier       double default 1 not null,
    scoreRequirement int    default 0 not null
);
```