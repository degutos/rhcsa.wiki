### Sed - Stream editor


#### Print out 4th line
`# sed -n 4p sedfile.txt`


#### Replace some content
`# sed -i s/four/FOUR/g sedfile.txt`

- the `-i` option is to change content in the same file. Default is to change on the default output (screen)


#### Delete fourth line
`# sed -i '4d' sedfile.txt`


