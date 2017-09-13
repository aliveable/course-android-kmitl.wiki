# INTEND
- เป็นสิ่งที่ใช้ในการย้าย และ ส่งข้อมูล ไปยัง Activity อื่น ๆ และ ยังสามารถใช้ส่งข้อมูลไปให้แอพพลิเคชั่นอื่นได้ด้วย Intent

### Explicit Intent

เป็น Intent ที่ส่งไปยัง Activity อื่นๆที่เราระบุใว้

``Intent intent = new Intent(FirstActivity.this, SecondActivity.class);``

### Implicit Intent

- เป็น Intent ที่ต้องระบุคุณลักษณะของข้อมูลก่อนที่เราส่งไป 

```
Intent intent = new Intent(Intent.ACTION_SEND);
intent.setType("text/plain");
startActivity(intent);
```

## Intend สามารถส่งได้ 2 แบบ

### Serializable

- ถูกออกแบบมาเพื่อ java ทำให้สามารถนำมา implement ได้ง่าย

### Parcelable

- ถูกออกแบบมาเพื่อ android ทำให้สามารถทำงานบน android ได้ดีกว่าแบบ Serializable แต่ก็แลกมากับการที่ implement ได้ยาก
