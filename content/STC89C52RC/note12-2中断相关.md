---
title: note12-2中断相关
created: 2026-12-08 15:41:11
---

``` c
#include <reg51.h>
#include <intrins.h>
#include "delay.h"

unsigned char run;
unsigned char dir;

void INT0_ISR()
{
    IT0 = 1;
    EX0 = 1;
    EA  = 1;
    PX0 = 1;
}

void INT0_Service () interrupt 0
{
    switch(P2 & 0xf0)
    {
        case 0xe0:run = 1;break;
        case 0xd0:run = 0;break;
        case 0xb0:dir = 1;break;
        case 0x70:dir = 0;break;
        default:break;
    }
}

void main()
{
    unsigned char temp = 0xfe;
    INT0_ISR();
    while(1)
    {
        if(run)
        {
            P1 = temp;
            if(dir)
            {
                temp = _crol_(temp,1);
            }
            else
            {
                temp = _crol_(temp,1);
            }
            delay(1000);
        }
    }
}
```