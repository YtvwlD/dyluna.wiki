Dyluna uses Python 2.7, but it should be compatible with Python 3 - although, I haven't tested it.

Otherwise, it uses:
 * werkzeug
 * OpenID
 * mysql.connector

And you need to submodulise the git submodules.

	git submodule init
	git submodule update --depth=1

