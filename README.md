app.js:
var apiRouter = require('./routes/api');

app.use('/', indexRouter);
app.use('/users', usersRouter);
app.use('/api', apiRouter);

api.js:
var express = require('express');
var router = express.Router();

var apiUsersRouter = require('./apiUsers');

// Parent-level middleware
router.use(function(req, res, next) {
    console.log('Parent API Middleware');
    next();
});

// Mount child router
router.use('/users', apiUsersRouter);

module.exports = router;

apiUsers.js:
var express = require('express');
var router = express.Router();

// Child-level middleware
router.use(function(req, res, next) {
    console.log('Child Users Middleware');
    next();
});

// GET all users
router.get('/', function(req, res) {
    res.send('List of all users');
});

// GET user by ID
router.get('/:id', function(req, res) {
    res.send('User ID: ' + req.params.id);
});

module.exports = router;


const { body, validationResult } = require('express-validator');

// POST route with validation
router.post('/register',
   body('name').notEmpty().withMessage('Name is required'),
   body('email').isEmail().withMessage('Enter a valid email'),
   body('age').isInt({ min: 18 }).withMessage('Age must be 18 or above'),
   function(req, res) {
     const errors = validationResult(req);

         if (!errors.isEmpty()) {
            return res.status(400).json({ errors: errors.array() });
        }

         res.send('Student registered successfully');
    }
);



app.js:

var mongoose = require('mongoose');

// Connect to MongoDB
mongoose.connect('mongodb://127.0.0.1:27017/studentDB')
   .then(() => console.log('MongoDB Connected'))
   .catch(err => console.log(err));

models/Student.js:

var mongoose = require('mongoose');

// Define Student Schema
var studentSchema = new mongoose.Schema({
    name: String,
    usn: String,
    email: String,
    age: Number
});

// Create Student Model
var Student = mongoose.model('Student', studentSchema);

module.exports = Student;

routes/users.js:

var express = require('express');
var router = express.Router();
var Student = require('../models/Student');

// POST - Add a new student
router.post('/add', function(req, res) {
   var student = new Student({
       name: req.body.name,
       usn: req.body.usn,
       email: req.body.email,
       age: req.body.age
   });

      student.save()
        .then(function() {
            res.send('Student added successfully');
       })
        .catch(function(err) {
            res.status(500).send(err.message);
       });
});

// GET - Display all students
router.get('/all', function(req, res) {
    Student.find()
      .then(function(students) {
          res.json(students);
     })
      .catch(function(err) {
          res.status(500).send(err.message);
     });
});

module.exports = router;



module/student.js:

var mongoose = require('mongoose');

// Define Student Schema
var studentSchema = new mongoose.Schema({
    name: String,
    usn: String,
    email: String,
    age: Number
});

// Create Student Model
var Student = mongoose.model('Student', studentSchema);

module.exports = Student;


routes/users.js:

1 var express = require('express');
2 var router = express.Router();
3 var Student = require('../models/Student');
4
5 // UPDATE - Update student details
6 router.put('/update', function(req, res) {
7 Student.findOneAndUpdate(
8      { usn: req.body.usn },
9      {
10          name: req.body.name,
11         email: req.body.email,
12         age: req.body.age
13      },
14      { new: true }
15 )
16 .then(function(student) {
17     if (!student) {
18         return res.send('Student not found');
19      }
20       res.send('Student updated successfully');
21 })
22 .catch(function(err) {
23      res.status(500).send(err.message);
24 });
25 });
26
27 // DELETE - Delete a student
28 router.delete('/delete', function(req, res) {
29 Student.findOneAndDelete({ usn: req.body.usn })
30 .then(function(student) {
31      if (!student) {
32         return res.send('Student not found');
33      }
34      res.send('Student deleted successfully');
35 })
36 .catch(function(err) {
37      res.status(500).send(err.message);
38 });
39 });
40
41 module.exports = router;




models/Users.js:

var mongoose = require('mongoose');

var userSchema = new mongoose.Schema({
    username: {
       type: String,
       required: true
    },
    password: {
       type: String,
       required: true
    },
    salt: {
       type: String,
       required: true
    }
});

module.exports = mongoose.model('User', userSchema);


routes/users.js:

var express = require('express');
var router = express.Router();
var crypto = require('crypto');
var User = require('../models/Users');

// User Registration
router.post('/register', async function(req, res) {
   var username = req.body.username;
   var password = req.body.password;

      if (!username || !password) {
         return res.status(400).send('Username and password are required');
      }

      var salt = crypto.randomBytes(16).toString('hex');

      crypto.scrypt(password, salt, 64, async function(err, hash) {
        if (err) {
           return res.status(500).send('Password hashing failed');
        }

            try {
               var user = new User({
                   username: username,
                   password: hash.toString('hex'),
                   salt: salt
              });

                await user.save();
                res.send('User registered successfully');
             } catch (error) {
                res.status(500).send('Registration failed');
            }
      });
});

// User Login
router.post('/login', async function(req, res) {
  var username = req.body.username;
  var password = req.body.password;

  if (!username || !password) {
     return res.status(400).send('Username and password are required');
  }

      try {
         var user = await User.findOne({ username: username });

         if (!user) {
            return res.status(401).send('Invalid username or password');
        }

         crypto.scrypt(password, user.salt, 64, function(err, hash) {
           if (err) {
              return res.status(500).send('Authentication failed');
          }

           var storedHash = Buffer.from(user.password, 'hex');

          if (crypto.timingSafeEqual(hash, storedHash)) {
              res.send('Login successful');
           } else {
              res.status(401).send('Invalid username or password');
          }
         });
       } catch (error) {
         res.status(500).send('Login failed');
      }
});

module.exports = router;




netstat -ano | findstr :3000
taskkill /PID <PID> /F
