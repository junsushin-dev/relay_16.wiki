# backend - DB

## members

전세웅

## contents
* db type : mysql of NCP
* db model
   > users : [id,nickname,password,character,job,hobby]

   > userkeywords : [id,userid,keyword]
* db sync by ORM - Sequelize
   > refer : http://52.78.22.201/tutorials/expressjs/expressjs_orm_two/#tocAnchor-1-4

   > !!!!relay16/src/sequelize/models/index.js -- comments part on => `node index.js`  to sync force, this function reset all db, jo sim!!

* db connect config (dotenv)
   > relay_16/src/sequelize/config.js -- using .env file and .gitignore please DM to J180_전세웅 

* api service - set api url by __dir structure and filename for later extension
   > user : readOne,Create,Update

   > userkeyword : readAll, readOne, Create

* made sample code for help using sequelize in node, please check relay_16/src/sample.js








