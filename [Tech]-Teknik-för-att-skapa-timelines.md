# Timelines

## R
1. https://www.rdocumentation.org/packages/timelineS/versions/0.1.1
2. https://daattali.com/shiny/timevis-demo/ 

### timevis
```
install.packages("timevis")
library(timevis)

data <- data.frame(
  id      = 1:4,
  content = c("Item one", "Item two","Ranged item", "Item four"),
  start   = c("2016-01-10", "2016-01-11","2016-01-20", "2016-02-14 15:00:00"),
  end     = c(NA, NA, "2016-02-04", NA)
)

data
timevis(data)
```

https://daattali.com/shiny/timevis-demo/