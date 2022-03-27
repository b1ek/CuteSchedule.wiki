# Creating grades
So, let's say you have one simple grade:
```yml
grades:
   1:
      name: 1st
      cabinet: 4
      teacher: ...
      schedule: [...]
```
# Creating teachers
In the first place, you gotta to set the teacher first.
The teacher is set up like this: `id1: [name, fullName, cabinet]`

Let's create a John Doe who works in cabinet 4:
```yml
teachers:
   jd1: [J. Doe, John Doe, 4]
```
Looks pretty easy, yeah?

Ok, now we can assign John Doe to the 1st grade just typing in his id:
```yml
1:
   name: 1st
   teacher: jd1
   ...
```
Please note that you have to remember or write down all id's. They have to be the exact.

# Creating classes(lessons)
Ok so now's the hardest part(which is pretty easy tho).

First, you gotta declare a class: `id1: [tid, name, cab]` in which `tid` means Teacher ID.
Or you can be fancy:
```yml
lessons:
   id1:
      teacher: jd1
      name: An example
      cabinet: .
```

Lets create a simple class with name `Coding class`, id `cd1`, `jd1` as the teacher and it will be going in `1b` cabinet:
```yml
cd1: [jd1, Coding classm 1b]
```

That's all about declaring. Now is the hardest part: Building a schedule.
Let's say the class with id `1` has a 1 coding class on monday, and another one at friday.
Normally, you will write it like this:
| Monday | Friday |
| ------ | ------ |
| Coding class | Coding class | 

But since computers don't understand human language that much, you gotta to write it like this:
```yml
   schedule: [
      [cd1], # Its monday with 1 class with id cd1
      [], # Its tuesday that has no classes
      [], # Nor does wednesday
      [], # and thursday
      [cd1] # And there is a class on friday!
]
```
And the computer will se it as in the table upper.

Ok, so lets add this schedule to the grade with id `1`:
```yml
grades:
   1:
      name: The 1st grade
      teacher: jd1
      schedule: [
         [cd1], # 1 Class on monday
         [],
         [],
         [],
         [cd1], # Another one on friday.
         [] # And you gotta leave Sunday.
      ]
```

# Properly declaring it all
I told you how to create teachers, classes and grades BUT i didn't told you how to properly write them down in the config!
This is pretty easy too, but very important.

To declare some teachers, you have to write in the file this:
```yml
teachers:
   some-teacher: [...]
```
Please note that this tab is very important. If you don't leave it, the program won't see your teachers.
Why? Computers are dumb.

The same goes with classes and grades:
```yml
classes:
   ...

grades:
   ...
```

And with that, your final file should look like this:```yml
config:
   (some settings here)

teachers:
   jd1: [J. Doe, John Doe, 4c]

classes:
   cd1-1:
      name: Coding class
      teacher: jd1
      cabinet: 4c # You dont need to set the cabinet id its already set in the grade

grade:
   1:
      name: 1st grade
      teacher: jd1
      cabinet: 4c
      schedule: [
         [cd1], # monday
         [],
         [],
         [],
         [cd1], # friday
         []
      ]
```

And that's pretty much it. Thanks for reading.