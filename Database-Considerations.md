Here are some of the requirements for our database solution:

 - Strong, built-in security
 - User accounts
 - Good support for date objects

Though not critical, here are some other things we'd like to see:

 - Real-time push updates
 - Offline editing
 - Geographical queries


## Database Ratings

0 - Not acceptable to 5 - Highly desirable  
? - unknown

| Feature                        | RethinkDB       | CouchDB/PouchDB | Redis           |
| ------------------------------ |:---------------:|:---------------:|:---------------:|
| Security                       | ?               | ? [1]           | ?               |
| User Accounts / auth / OAuth   | ?               | ?               | ?               |
| Supports Date objects          | ?               | ?               | ?               |
| Real-time push updates         | ?               | ?               | ?               |
| Offline editing                | ?               | ?               | ?               |
| Geographical queries           | ?               | ?               | ?               |


## CouchDB/PouchDB

- NOTE 1:  

  > CouchDB has the idea of an admin user (e.g. an administrator, a super user, or root) that is allowed to do anything to a CouchDB installation. **By default, everybody is an admin.** If you don’t like that, you can create specific admin users with a username and password as their credentials.  

  (emphasis Sean's)


## Concept Data Structure
```js
const data = {
  users: {
    'dave-guid': { name: 'David Davison XII' },
    'bob-guid': { name: 'Bob' },
  },

  events: {
    'event-guid': {
	  title: 'OSS Bacon CRUD app',
	  notes: `Cuz the world needs more bacon.`,

	  tags: ['Ruby'],

	  dates: {
		start: Date,
		end: Date,
	  },

	  involved: {
		'dave-guid': { going: 'NO', role: 'ORGANIZER' },

		// "role" is "PARTICIPANT" by default
		'bob-guid': { going: 'MAYBE' },
      },
    },
  },
}
```