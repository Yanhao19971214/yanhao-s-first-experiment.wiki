Welcome to the yanhao-s-first-experiment wiki!
This is my first experiment's code:

#include <IRremote.h>
 2 #include <U8glib.h>
 3 #define INTERVAL_LCD             20             //定义OLED刷新时间间隔  
 4 int RECV_PIN = 10;
 5 #include "Wire.h"
 6 IRrecv irrecv(RECV_PIN);
 7 decode_results results;
 8 unsigned long lcd_time = millis();                 //OLED刷新时间计时器
 9 U8GLIB_SSD1306_128X64 u8g(U8G_I2C_OPT_NONE);     //设置OLED型号  
10 //-------字体设置，大、中、小
11 #define setFont_L u8g.setFont(u8g_font_7x13)
12 #define setFont_M u8g.setFont(u8g_font_fixed_v0r)
13 #define setFont_S u8g.setFont(u8g_font_fixed_v0r)
14 #define setFont_SS u8g.setFont(u8g_font_fub25n)
15 
16 
17 //遥控器按键编码定义
18 
19 #define NUM_1 0x1FE807F      //数字1  A
20 #define NUM_2 0x1FE40BF      //数字2  B
21 #define NUM_3 0x1FEC03F      //数字3  C
22 
23 
24 
25 
26 void setup() {
27     Serial.begin(9600);
28     irrecv.enableIRIn(); // 启动红外解码
29     Serial.println("Initialisation complete.");
30 }
31 
32 
33 
34 
35 void loop() {
36   if (irrecv.decode(&results)) {
37     Serial.println(results.value, HEX);
38     u8g.firstPage();
39     u8g.print("  ");
40     do {
41           switch (results.value)
42             {
43               
44                 case NUM_3:
45                     setFont_SS;
46                   u8g.setPrintPos(30, 49);
47                    u8g.print(" 14 ");
48                    break;
49                  case NUM_2:
50                      setFont_SS;
51                   u8g.setPrintPos(30, 49);
52                    u8g.print(" 13 ");
53                    break;
54                  case NUM_1:
55                      setFont_SS;
56                   u8g.setPrintPos(30, 49);
57                    u8g.print(" 520 ");
58                    break;
59               
60             }
61                 
62     }   while( u8g.nextPage() );
63     irrecv.resume();  //接收下一个值
64   }
65 }