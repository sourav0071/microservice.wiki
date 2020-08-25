CREATE TABLE productservice.product (
    id int  primary Key auto_increment,
    name varchar(100) NULL,
    price decimal(10, 2) NULL,
    descriptions varchar(255) NULL);

CREATE TABLE productservice.review(
    review_id int primary key auto_increment,
    stars int NULL,
    author varchar(100) NULL,
    body varchar(255) NULL,
    id int NOT NULL);

CREATE TABLE productservice.cart (
    cart_id int primary key auto_increment,
    item_id int not null,
    qty int not null,
    user varchar(50) not null);

CREATE TABLE productservice.order (
    order_id int primary key auto_increment,
    date datetime,
    amount decimal(10, 2) not null,
    user varchar(50) not null);