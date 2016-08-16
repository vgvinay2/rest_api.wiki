````ruby
3  Tossing a coin we can get either head or tail write a function toss() which return head or tails with equal probability

#Key pont is while tossing we dont know what outcome will come so i am taking any random no and dividing by 2 if #even Head else Tail"
    def toss()
	  if rand(999)%2==0
	    return 'HEAD' 
	  else
	    return 'TAIL' 
	  end
    end
````
