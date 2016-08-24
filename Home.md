Welcome to the Springboard wiki!

Important Links:
Google Style Guide R: https://google.github.io/styleguide/Rguide.xml#comments <br />
Simple examples: http://www.endmemo.com/program/R/replace.php <br />
http://r-pkgs.had.co.nz/git.html <br />
https://www.rstudio.com/wp-content/uploads/2015/02/data-wrangling-cheatsheet.pdf <br />
http://www.statmethods.net/ <br />
http://adv-r.had.co.nz/Style.html <br />
http://rseek.org/ <br />
<br />
https://github.com/gimoya/theBioBucket-Archives/blob/master/R/RegEx_Examples.R

Vectors are one-dimension arrays that can hold numeric data, character data, or logical data. In other words, a vector is a simple tool to store data. For example, you can store your daily gains and losses in the casinos.<br />
<br />
# Roulette winnings from Monday to Friday
<br />
roulette_vector <- c(-24, -50, 100, -350, 10)
<br />
<br />
# Assign days as names of <br />
poker_vector
names(poker_vector) <- c("Monday", "Tuesday", "Wednesday", "Thursday", "Friday")<br />
<br />
# Assign the names of the day to roulette_vector and poker_vector
<br />
names(poker_vector) 	<-   	days_vector
<br />
names(roulette_vector) 	<-	days_vector<br />