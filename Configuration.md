Copy the `SQLcon.sample.py` to `SQLcon.py` and replace a few things inside of it:

	return connect(user="REPLACE_SQL_USER", password="REPLACE_SQL_PASSWORD",
			host="REPLACE_SQL_HOST", database="REPLACE_SQL_DB")

Then, you may want to replace some of the `REPLACE` strings.

Simply see what to replace:

	grep -R REPLACE .

Replace something:

	find . -type f -exec sed -i "s/REPLACE_GAME_NAME/my super awesome game/g" \{\} \;
