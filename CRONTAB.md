### CRONTAB
```
crontab -e  예약된 작업 수정
crontab -l  예약된 작업리스트
crontab -r : 예약된 작업 삭제

```

### CRONTAB 파일 형식
```
*(분) *(시간) *(일 1~31) *(월 1~12) *(요일 0~6) User-name command to be executed

분 : 0~ 59
시간: 0~23
일 : 1~31
월 : 1~12
요일: 0~6 ( 0 또는 7 = 일요일, 1=월, 2=화, 3=수, 4목, 5금, 6토)

```

### 예
```
10 * * * * /home/ncadmin/CronShell/CM_DATA_LOADER_VOC_H.csh > /dev/null
```