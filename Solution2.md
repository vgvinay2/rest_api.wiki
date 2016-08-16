````ruby
2 A file is given which consist 3 column date city and tempeture for ex:
Date          City       Temperature
09-11-2015    Delhi          45
09-11-2015    Bangalore      24
09-11-2015    Ranchi         28

it huold support fallowing type of queries:
1 What is the temperarture of Bangalore on 9th November
2 Give 5 hottest/coldest cities name on 9nth november 
Query should be minimumn and what dadatstructure will you use 
Solution: 
As i m cosidering file is Excel or csv so first i wil creat a  table with these 3 fileds let name wethers with data ,city and temprature fields 
now i will import this  file in two our  table and now its will easy to trigger a query on the table 

1   params[:date]="Nov", params[:city]="bangalore" 
    Wether.where(date: params[:date],city: params[:city])
2  a. Wether.where(date: params[:date]).where(temprature < 10).limit(5) #for coldest cities name 
   b. Wether.where(date: params[:date]).where(temprature > 30).limit(5) #for hotest cities name 


````