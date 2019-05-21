```
loadraw(nump,tile) > load nump.npz and load array tile. equivalent to numpy.loadz(nump)[tile]
tiletonparray(tile) > convert a pygame surface to a nparray
savetiles(nump,tiles) > convert all tiles in tiles array and save in nump.npz
numpysaveloadtest() > test loading and saving of np arrays
ctile(int x, int y, int tilesize) > get the tile the cords are in
tileloc(int tx, int ty, int tilesize) > take a tile x,y and convert to cords.
draw(map,int tilesize) > create a surface with the game map drawn on it
blankmap(int size,tile="") > create a map filled with tile
text_objects(text, font) > create text surface and rect
loadmap(mapname,ltiles={}) > load a map with tiles ltiles
lookuptile(arr,tiles) > lookup arr in tiles
savemap(map,filename,ltiles) > save map
randmap(size,tiles) > not used, makes random map with tiles
gettileatcords(x,y,size,map) > get the tile in map at the cords x,y
makedefaulttiles(tilesize) > create the default tiles
loadtiles() > load tiles
main(int maxfps = 60,int sctile = 32,int tilesize = 16) > main game
```