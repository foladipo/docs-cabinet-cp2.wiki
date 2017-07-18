If you clone this project and want to fully use it, you'll need an admin user. Such a user isn't among the list of users that we seed using Sequelize. This is because if we did, that account's credentials would be open for all to see, and even if we strongly urge people to change them, some won't, and many might forget to do so. Therefore, you'll need to create the first an admin user yourself. Subsequently, this user can upgrade regular users to be admin users.

Note that we'll assume that the database you want to use for the steps below is running on your local machine i.e the database is accessible on `localhost`.

## The info you'll need

In order to do this, you'll need the following info:

- DATABASE_NAME: the name of your database.

- ADMIN_FIRST_NAME: the first name of your admin user.

- ADMIN_LAST_NAME: the last name of your admin user.

- ADMIN_EMAIL: the email of your admin user.

- ADMIN_FIRST_NAME: the first name of your admin user.

- HASHED_ADMIN_PASSWORD: You need to choose a strong password for your admin user (obviously). According to the general rules of this app, this password must contain at least one lower case letter, one upper case letter, one number and one symbol (i.e %, $, @ etc). However, this raw password can't be saved directly in the database: it is hashed first. So, install [bcryptjs](https://www.npmjs.com/package/bcryptjs) and generate a hashed password using
 `hashSync(PASSWORD, 10)`. The resultant string is what you'll use as HASHED_ADMIN_PASSWORD.

 **Note that the hashed string that `bcryptjs` will generate will contain `$` (dollar) symbols. Make**
 **sure you escape all of them. That is, replace all those `$` symbols with `\$`.**

## Creating the admin user

If you know how to use the PostgreSQL language, Postico etc, you can create the above user by yourself. But we have put together a single command that can help you get everything done. Note, though, that you'll need to have Postgres installed.

You can create an admin user as follows:

- Open a terminal or command prompt.

- Navigate into the root of the project using `cd`.

- Ensure you've created the project's tables (using `npm run db:migrate`) and seeded them (`npm run db:seed:all`).
- Finally, run the following command:
```bash
psql -c "INSERT INTO public.\"User\" \
    (\"id\",\"firstName\",\"lastName\",\"username\",\"password\",\"roleId\",\"createdAt\",\"updatedAt\") \
    VALUES (DEFAULT,'<ADMIN_FIRST_NAME>','<ADMIN_LAST_NAME>','<ADMIN_EMAIL>','<HASHED_ADMIN_PASSWORD>',0,'2017-06-14 17:01:40.739 +00:00','2017-06-14 17:01:40.739 +00:00')" -d <DATABASE_NAME>
```

## All done!

That's it! You've created your first admin user. If you need more admin users, get them to sign up as regular users and just use this admin user to upgrade them to the role of admins.

Finally, don't forget to add the credentials of this account to your `.env` file.


