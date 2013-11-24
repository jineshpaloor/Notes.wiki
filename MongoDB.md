1. Head over to the official download page and grab the binaries from the first row (the recommended
stable version) for your operating system of choice. For development purposes,
you can pick either 32-bit or 64-bit.
2. Extract the archive (wherever you want) and navigate to the bin subfolder. Don't execute
anything just yet, but know that mongod is the server process and mongo is the client shell
- these are the two executables we'll be spending most of our time with.
3. Create a new text file in the bin subfolder named mongodb.config
4. Add a single line to your mongodb.config: dbpath=PATH_TO_WHERE_YOU_WANT_TO_STORE_YOUR_DATABASE_FILES
. For example, on Windows you might do dbpath=c:\mongodb\data and on Linux you might
do dbpath=/etc/mongodb/data
5. Make sure the dbpath you specified exists
6. Launch mongod with the --config /path/to/your/mongodb.config parameter.
  $ cd to installation directory
  $ sudo su
  $ bin/mongod --config bin/mongodb.config
  
Error Handling:
===============
    * Remove lock files: sudo rm /etc/mongodb/data/mongod.lock
    * bin/mongod --repair

MONGODB Console
==============
    ➜  mongodb-linux-i686-2.2.3  bin/mongo
    MongoDB shell version: 2.2.3
    connecting to: test
    > use nodetest1
    switched to db nodetest1
    > db.usercollection.insert({"username" : "testuser1", "email" : "testuser1@testdomain.com"})
    > db.usercollection.find().pretty()
    {
        "_id" : ObjectId("5291a24406ecb8c2ab4ac10b"),
        "username" : "testuser1",
        "email" : "testuser1@testdomain.com"
    }
    > newstuff = [{ "username" : "testuser2", "email" : "testuser2@testdomain.com" }, { "username" : "testuser3", "email" : "testuser3@testdomain.com" }]
    [
        {
                "username" : "testuser2",
                "email" : "testuser2@testdomain.com"
        },
        {
                "username" : "testuser3",
                "email" : "testuser3@testdomain.com"
        }
    ]
    > db.usercollection.insert(newstuff);