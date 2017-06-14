# Project#2 2014038059 오경수

## 상세설명

![](http://postfiles16.naver.net/MjAxNzA2MTRfMjAz/MDAxNDk3NDE2MjA5ODA4.44xyEaiCS2EUz0If9sUHTU65L9kseIsmerxWyd7k4Kwg.cnRzF2crGaR5owsSPl9CnGxUh4VyjgCg-XNOx4AkGIEg.PNG.dhrudtn7187/noname01.png?type=w3)

* 게임 시작화면을 생성했고 아무키나 클릭시 시작 
  `def showTextScreen(text,font1, font2 ,textcolor,shadowcolor):
    # 글씨 그림자 출력
    titleSurf, titleRect = makeTextObjs(text, font1, shadowcolor)
    titleRect.center = (int(WINDOWWIDTH / 2), int(WINDOWHEIGHT / 2))
    DISPLAYSURF.blit(titleSurf, titleRect)

    # 글씨 출력
    titleSurf, titleRect = makeTextObjs(text, font1, textcolor)
    titleRect.center = (int(WINDOWWIDTH / 2) - 3, int(WINDOWHEIGHT / 2) - 3)
    DISPLAYSURF.blit(titleSurf, titleRect)

    #"Press a key to play." 출력
    pressKeySurf, pressKeyRect = makeTextObjs('Press a key to play.', font2, textcolor)
    pressKeyRect.center = (int(WINDOWWIDTH / 2), int(WINDOWHEIGHT / 2) + 100)
    DISPLAYSURF.blit(pressKeySurf, pressKeyRect)

    while checkForKeyPress() == None:
        pygame.display.update()
        FPSCLOCK.tick()`

* ![](http://postfiles10.naver.net/MjAxNzA2MTRfMTU3/MDAxNDk3NDE2MjEwMTIw.EmY6agUnSGU_Zp-ZmFC3pNFEFph7RzPLBfwP8Je69KIg.oHAmTCFyRoMiLTHvev46wV2IJG3TZBTK0P5dLbNwrGUg.PNG.dhrudtn7187/noname02.png?type=w3)

![](http://postfiles8.naver.net/MjAxNzA2MTRfMzcg/MDAxNDk3NDE2MjEwNTE2.IQVehzpjG-K3Ar5E0f2UQHziWCq9shn2PT2BUCsIypsg.on3SRC7zAanVSGoA6lFIL03xVZj6N4C6bnYExWtVvF0g.PNG.dhrudtn7187/noname03.png?type=w3)
