Welcome to the yanhao-s-first-experiment wiki!
This is my first experiment's code:

#include <IRremote.h>
#include <U8glib.h>
#define INTERVAL_LCD             20             //定义OLED刷新时间间隔  
int RECV_PIN = 10;
#include "Wire.h"
IRrecv irrecv(RECV_PIN);
decode_results results;
unsigned long lcd_time = millis();                 //OLED刷新时间计时器
U8GLIB_SSD1306_128X64 u8g(U8G_I2C_OPT_NONE);     //设置OLED型号  
//-------字体设置，大、中、小
#define setFont_L u8g.setFont(u8g_font_7x13)
#define setFont_M u8g.setFont(u8g_font_fixed_v0r)
#define setFont_S u8g.setFont(u8g_font_fixed_v0r)
#define setFont_SS u8g.setFont(u8g_font_fub25n)


//遥控器按键编码定义

#define NUM_1 0x1FE807F      //数字1  A
#define NUM_2 0x1FE40BF      //数字2  B
#define NUM_3 0x1FEC03F      //数字3  C




void setup() {
    Serial.begin(9600);
    irrecv.enableIRIn(); // 启动红外解码
    Serial.println("Initialisation complete.");
}




void loop() {
  if (irrecv.decode(&results)) {
    Serial.println(results.value, HEX);
    u8g.firstPage();
    u8g.print("  ");
    do {
          switch (results.value)
            {
              
                case NUM_3:
                    setFont_SS;
                  u8g.setPrintPos(30, 49);
                   u8g.print(" 14 ");
                   break;
                 case NUM_2:
                     setFont_SS;
                  u8g.setPrintPos(30, 49);
                   u8g.print(" 13 ");
                   break;
                 case NUM_1:
                     setFont_SS;
                  u8g.setPrintPos(30, 49);
                   u8g.print(" 520 ");
                   break;
              
            }
                
    }   while( u8g.nextPage() );
    irrecv.resume();  //接收下一个值
  }
}