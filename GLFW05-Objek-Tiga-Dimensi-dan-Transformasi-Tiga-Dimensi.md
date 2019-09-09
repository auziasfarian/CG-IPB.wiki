# **PRAKTIKUM GRAFIKA KOMPUTER**

## **Pertemuan 5 : Objek Tiga Dimensi dan Transformasi Tiga Dimensi**


### Membuat Grid
```cpp
static void grid(int x, int y)
{
    int i;
    glColor3f(.2,.2,.2);
    glBegin(GL_LINES);
    for(i=-x; i<=x; i++)
    {
        glVertex2f(i,-y);
        glVertex2f(i,y);
    }
    for(i=-y; i<=y; i++)
    {
        glVertex2f(-x,i);
        glVertex2f(x,i);
    }
    /*glColor3f(0.7,1,0.7);
    glVertex2f(-x,0);
    glVertex2f(x,0);
    glVertex2f(0,-y);
    glVertex2f(0,y);*/
    glEnd();

}

void display()
{
    grid(10,10);
}
```

Tugas : Membuat Kincir

### Transformasi 3D pada objek kubus
Salin kode program .cpp berikut:

```cpp
static void grid(int x, int y)
{
    int i;
    glColor3f(.2,.2,.2);
    glBegin(GL_LINES);
    for(i=-x; i<=x; i++)
    {
        glVertex2f(i,-y);
        glVertex2f(i,y);
    }
    for(i=-y; i<=y; i++)
    {
        glVertex2f(-x,i);
        glVertex2f(x,i);
    }
    /*glColor3f(0.7,1,0.7);
    glVertex2f(-x,0);
    glVertex2f(x,0);
    glVertex2f(0,-y);
    glVertex2f(0,y);*/
    glEnd();

}

void display()
{
    grid(10,10);
}
```