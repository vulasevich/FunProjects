import pygame
import random
import colorsys
import time 
pygame.init()


size=128
cellsize=6

screen = pygame.display.set_mode((size*cellsize*2, size*cellsize))
pygame.display.set_caption("Color difusion")


rows = size*2
cols = size
grid=[]

def randomColor():

    r, g, b = colorsys.hsv_to_rgb(random.random(), 1, 1)
    return (r * 255, g * 255, b * 255)

def mixColors(color1,color2):
    return(int((color1[0]+color2[0])/2),int((color1[1]+color2[1])/2),int((color1[2]+color2[2])/2))

for x in range(rows):
    column=[]
    for y in range(cols):
        column.append(randomColor())
    grid.append(column)


def averageColor(x,y):
    a,b,c,d = getColor(x+1,y), getColor(x-1,y), getColor(x,y+1), getColor(x,y-1)
    grid[x][y]=(int((a[0]+b[0]+c[0]+d[0])/4),int((a[1]+b[1]+c[1]+d[1])/4),int((a[2]+b[2]+c[2]+d[2])/4))
    updateSquare(x,y)
def getColor(x, y):
    if x < 0 or y < 0:
        return randomColor()
    try:
        return grid[x][y]
    except IndexError:
        return randomColor()

def exchangeColors(x,y,repeat):
    changeColor(x,y, x+1,y,repeat), changeColor(x,y, x-1,y,repeat), changeColor(x,y, x,y+1,repeat), changeColor(x,y, x,y-1,repeat)
def changeColor(oldx,oldy, x,y, repeat):
    try: grid[x][y]
    except IndexError:
        return 
    grid[x][y]
    grid[x][y] = grid[oldx][oldy] = mixColors(grid[x][y],grid[oldx][oldy])
    updateSquare(x,y)
    updateSquare(oldx,oldy)
    if repeat>0:
        #if random.randint(0,10)>=repeat:
        exchangeColors(x,y,repeat-1)
    return 

def addRandomColor(x,y,repeat):
    if random.randint(0,100) == 0:
        col=randomColor()
        grid[x][y]=(col)
        exchangeColors(x,y,repeat)
        updateSquare(x,y)
        grid[x][y]=(col)


def logic():
    x=random.randint(0,size*2-1)
    y=random.randint(0,size-1)

    exchangeColors(x,y,0)
    #averageColor(x,y)

def updateSquare(x,y):
    pygame.draw.rect(screen, (grid[x][y]),
    pygame.Rect(x*cellsize,y*cellsize,cellsize,cellsize))

for x in range(0, size*2):
    for y in range(0, size):
        updateSquare(x,y)
    


    


clock = pygame.time.Clock()

running = True
while running:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    for i in range(20):
        logic()

    pygame.display.update()
    clock.tick(240)
pygame.quit()