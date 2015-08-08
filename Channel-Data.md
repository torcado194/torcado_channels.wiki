The channel data in the code is an array of channels, which are nameless objects. Each object has 4 keys assigned to it: 2 strings (name and color), 1 boolean (isOn, whether the channel is active or not), and 1 array (the list of blogs in the channel). 

## Format
```
'[]' wraps an array
'{}' wraps an object
'""' wraps a string
',' separates items in an array
Change:
'##' variable data such as blog names

[                                       Beginning of channels array
 {                                      Beginning of channel object
  "name":"#CHANNEL_NAME#",              Name of channel
  "color":"#CHANNEL_COLOR#",            Color of Channel (in hexadecimal requiring '#')
  "isOn":#BOOLEAN#,                     On/Off State of channel, default: true
  "blogs":                              Array of blogs in the channel
          [                             Beginning of blogs array
           {                            Beginning of blog object
            "name":"#BLOG_NAME#",       Name of blog
            "key":"#BLOG_KEY#"          Key of blog (leave blank, unless you know a blog's "tumblelog-key" somehow)
           },                           End of blog object

           {				
            "name":"#BLOG_NAME#",	
            "key":"#BLOG_KEY#"		
           }				
          ]                             End of blogs array
 },                                     End of channel object
                        //example object
 {					
  "name":"friends",		
  "color":"#c8fbb1",		
  "isOn":true,				
  "blogs":				
          [				
           {				
            "name":"gueszst",	
            "key":"tQ8UDjryE"		
           },				

           {				
            "name":"catcuisine",	
            "key":"daxjYFyKA"		
           }				
          ]
 }
]                                       End of channels array
```