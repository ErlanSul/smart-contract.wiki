![Screenshot_1](https://user-images.githubusercontent.com/46785970/195783364-a2c4e6d9-97ba-4d17-95cd-819b71118106.png)

# Database
Запустить код в консоли базы 

create table orders_book
(
	id serial
			primary key,
	"user" varchar not null,
	token_a varchar not null,
	token_b varchar not null,
	amount_a varchar not null,
	amount_b varchar not null,
	amount_left_to_fill varchar not null,
	is_market boolean default true not null,
	is_active boolean default true not null,
	block_number integer not null,
	transaction_id varchar not null
)

