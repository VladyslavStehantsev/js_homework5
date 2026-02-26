var services = {
"Стрижка": 60,
"Гоління": 80,
"Миття голови": 100,
};
function price(obj) 
{ var sum = 0;
for (var key in obj) 
{ 
   sum = sum + obj[key]; 
    } return sum + " грн"; 
    }
     function minPrice(obj) 
     { var min; 
     var first = true;
      for (var key in obj) 
      {
      if (first) 
      { 
        min = obj[key];
          first = false;
          } 
          else if (obj[key] < min) 
          { 
            min = obj[key];
           } 
           } 
           return min + " грн";
            } 
            function maxPrice(obj) 
            { 
              var max; var first = true; for (var key in obj) 
            { 
              if (first) 
              { 
                max = obj[key]; first = false; 
                } 
                else if (obj[key] > max) { max = obj[key];
                 } 
                 } 
                 return max + " грн"; 
                 } 
                 console.log("Загальна сума:", price(services));
                  console.log("Мінімальна ціна:", minPrice(services));
                   console.log("Максимальна ціна:", maxPrice(services));