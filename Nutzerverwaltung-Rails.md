## STORYBOARD-USER neu
User.create(email:“muster@muster.de”,name:“Max Mustermann”,password:“einsicherespassword”)
## STORYBOARD-USER VERWALTEN
bin/rails c
User.all.pluck(:id,:name)
u=User.find(1)
u.name=“Tester”
u.save

