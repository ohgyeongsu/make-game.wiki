# Project#2 2014038059 오경수

## 알고리즘
![](http://postfiles1.naver.net/MjAxNzA2MTRfMTcw/MDAxNDk3NDI4Mzk4MjY1.Cs_PYRqKlQaBzcE47RCp3IQlqvnHXv0PSjYntU3fbtsg.DLjWzzHEJU6GS8f8SHIQPheCzsWrzDOxEt8yOcp7ajAg.PNG.dhrudtn7187/algorithrm.png?type=w3)
### 상세설명
===============================================================
![](http://postfiles16.naver.net/MjAxNzA2MTRfMjAz/MDAxNDk3NDE2MjA5ODA4.44xyEaiCS2EUz0If9sUHTU65L9kseIsmerxWyd7k4Kwg.cnRzF2crGaR5owsSPl9CnGxUh4VyjgCg-XNOx4AkGIEg.PNG.dhrudtn7187/noname01.png?type=w3)

게임 시작화면을 생성하고 아무키나 클릭시 시작

    `def showTextScreen(text,font1, font2 ,textcolor,shadowcolor):
     
    titleSurf, titleRect = makeTextObjs(text, font1, shadowcolor)
    titleRect.center = (int(WINDOWWIDTH / 2), int(WINDOWHEIGHT / 2))
    DISPLAYSURF.blit(titleSurf, titleRect)

    titleSurf, titleRect = makeTextObjs(text, font1, textcolor)
    titleRect.center = (int(WINDOWWIDTH / 2) - 3, int(WINDOWHEIGHT / 2) - 3)
    DISPLAYSURF.blit(titleSurf, titleRect)

    pressKeySurf, pressKeyRect = makeTextObjs('Press a key to play.', font2, textcolor)
    pressKeyRect.center = (int(WINDOWWIDTH / 2), int(WINDOWHEIGHT / 2) + 100)
    DISPLAYSURF.blit(pressKeySurf, pressKeyRect)

    while checkForKeyPress() == None:
        pygame.display.update()
        FPSCLOCK.tick()`

* 입력한 text와 font, textcolor, shadowcolor에 따라서 지정해준 좌표위로 화면에 글씨를 색깔과 폰트에 맞게 보여줍니다. 또한 아무런 키의 입력이 없을때는 계속해서 화면만 업데이트하면서 아무런 작업을 실행하지 않습니다.

===============================================================
![](http://postfiles10.naver.net/MjAxNzA2MTRfMTU3/MDAxNDk3NDE2MjEwMTIw.EmY6agUnSGU_Zp-ZmFC3pNFEFph7RzPLBfwP8Je69KIg.oHAmTCFyRoMiLTHvev46wV2IJG3TZBTK0P5dLbNwrGUg.PNG.dhrudtn7187/noname02.png?type=w3)

블럭을 손쉽게 쌓기 위해서 시간적인 도움이 되고자 화면에 라인을 표시

    `def drawBoard(board): 
    pygame.draw.rect(DISPLAYSURF, BORDERCOLOR, (XMARGIN - 3, TOPMARGIN - 7, (BOARDWIDTH * BOXSIZE) + 8, (BOARDHEIGHT * BOXSIZE) + 8), 5)
    for i in range(0,9):
        pygame.draw.line(DISPLAYSURF, BORDERCOLOR, (153 + BOXSIZE * i, 66), (153 + BOXSIZE * i, 477), 3)

    for x in range(BOARDWIDTH):
        for y in range(BOARDHEIGHT):
            drawBox(x, y, board[x][y])`

* pygram.draw.rect로 사각형을 pygame.draw.line으로 선을 그릴 수 있는데 화면에 표시하고자 하는 좌표를 설정해 주면 지정한 테두리 색깔(BORDERCOLOR)과 굵기로 화면에 표시합니다.


게임 시작시 저장한 노래 중 랜덤으로 재생

        `if random.randint(0, 1) == 0:
            pygame.mixer.music.load('Time Trials.mp3')
        else:
            pygame.mixer.music.load('SURV1V3.mp3')
        pygame.mixer.music.play(-1, 0.0)`

* 숫자의 범위를 주고 랜덤으로 하나를 생성하라고 했을 때 어떤 숫자가 나오냐에 따라서 실행하는 노래를 숫자마다 지정해서 실행한다.


스페이스바 클릭시 블럭이 한번에 바닥 또는 블럭에 충돌전까지 한번에 내려가면서 효과음 재생

                  `elif (event.key == K_SPACE or event.key == 13):
                    Boo = pygame.mixer.Sound('Attack.wav')
                    Boo.play()
                    movingDown = False
                    movingLeft = False
                    movingRight = False
                    for i in range(1, BOARDHEIGHT):
                        if not isValidPosition(board, fallingPiece, adjY=i):
                            break
                    fallingPiece['y'] += i – 1`

* 스페이스바 또는 엔터가 키입력을 받으면 효과음이 재생되도록 했으며 for문을 통해서 스페이스를 입력받았을 때 그 y좌표에서 충돌이 되는 좌표까지를 검사해서 충돌되는 좌표를 만나면 그 좌표로 블럭을 이동시켜서 한번에 내릴 수 있습니다.

한 줄 가득 블럭이 쌓여서 그 줄이 지워질 때 효과음 재생

    `def removeCompleteLines(board):
    numLinesRemoved = 0
    y = BOARDHEIGHT - 1
    while y >= 0:
        if isCompleteLine(board, y):
            for pullDownY in range(y, 0, -1):
                for x in range(BOARDWIDTH):
                    board[x][pullDownY] = board[x][pullDownY-1]
            for x in range(BOARDWIDTH):
                board[x][0] = BLANK
            numLinesRemoved += 1
            pop = pygame.mixer.Sound('Boom.wav')
            pop.play()
        else:
            y -= 1
    return numLinesRemoved`

* isCompleteLines이라는 함수를 통해서 한줄에 블럭이 꽉차있는지 바닥부터 올라가면서 검사하는데 True이면 해당하는 줄의 블럭을 모두 BLANK로 만들고 numLinesRemoved라는 변수에 1을 더한다음에 pop에 저장되어있는 효과음을 실행하면서 numLinesRemoved를 린터해줍니다.

SCORE가 높아지다보면 LEVEL이 높아지는데 LEVEL이 높아지면 블럭의 떨어지는 속도 증가

    `def calculateLevelAndFallFreq(score):
    level = int(score / 10) + 1
    fallFreq = 0.40 - (level * 0.02)
    return level, fallFreq`

* fallFreq를 속도로 지정해서 score가 어느 정도 올라갈때 level이 상승하고 그 상승된 level 값을 바탕으로 fallFreq값이 정해지는 level값이 커질 수록 fallFreq값이 작아지므로 블럭이 떨어지는 속도가 점점 빨라진다.

SCORE가 특정 범위안에 들어가면 블럭의 내려오는 속도 증가 및 다른 노래 재생

              `if score > 0 and score > dummy * 7 :
                    dummy += 1
                if score > 5 * dummy and score < 7 * dummy:
                    if musicplay == 0 and play == 0:
                        pygame.mixer.music.load('fire.mp3')
                        pygame.mixer.music.play(-1, 0.0)
                        musicplay += 1
                    level, fallFreq = calculateLevelAndFallFreq2(score)`

* score가 어느 점수 범위 내에 들어오면 원래 재생되고 있던 음악은 정지되고 다른 빠른 음악이 재생이 되며 어느 점수초과가 될때가지 블럭이 내려오는 속도가 빠른 상태로 유지됩니다.

숫자키 0과 -로 볼륨 조절가능

               `MUSICVOLUME = 0.5
                pygame.mixer.music.set_volume(MUSICVOLUME)
                elif (event.key == K_0):
                    if MUSICVOLUME < 0.5:
                        MUSICVOLUME += 0.1
                    pygame.mixer.music.set_volume(MUSICVOLUME)
                elif (event.key == K_MINUS):
                    if MUSICVOLUME > 0:
                        MUSICVOLUME -= 0.1
                    pygame.mixer.music.set_volume(MUSICVOLUME)`

* 숫자 0을 입력 받으면 volume의 값이 감소하게 -키를 입력 받으면 volume의 값이 증가하게 됩니다.

Q클릭시 음소거 다시 클릭시 음소거 해제

                 `elif (event.key == K_q):
                    if play == 0:
                        play = 1
                        pygame.mixer.music.pause()
                    else:
                        play = 0
                        pygame.mixer.music.unpause()`

* Q의 키값을 받게 되면 play라는 변수를 통해서 지금 재생하고 있으면 play값은 0이고 그 때 Q값을 받으면 play값을 1로 바뀌면서 음악을 일시정지하고 반대로 일시중지 상태에서 Q값을 받으면 play값이 0로 바뀌면서 일시정지되어있던 음악이 다시 재생됩니다.

R클릭시 첫 화면으로 가면서 게임 재시작 가능

                 `if (event.key == K_r):
                    pygame.mixer.music.stop()
                    return main()`

* R의 키값을 받게 되면 음악을 멈추면서 main()함수를 불러오게 해서 처음 게임이 시작할려고 하는 화면으로 돌아가서 재시작을 할 수 있습니다.

NEXT인터페이스를 추가해서 다음 블럭이 무엇이 나오는지 알 수 있음

    `def drawNextPiece(piece):
    nextSurf = BASICFONT.render('Next: =========', True, TEXTCOLOR)
    nextRect = nextSurf.get_rect()
    nextRect.topleft = (WINDOWWIDTH - 170, 120)
    DISPLAYSURF.blit(nextSurf, nextRect)

    nextSurf = BASICFONT.render('|                  |', True, TEXTCOLOR)
    nextRect = nextSurf.get_rect()
    nextRect.topleft = (WINDOWWIDTH - 120, 135)
    DISPLAYSURF.blit(nextSurf, nextRect)

    nextSurf = BASICFONT.render('|                  |', True, TEXTCOLOR)
    nextRect = nextSurf.get_rect()
    nextRect.topleft = (WINDOWWIDTH - 120, 150)
    DISPLAYSURF.blit(nextSurf, nextRect)

    nextSurf = BASICFONT.render('|                  |', True, TEXTCOLOR)
    nextRect = nextSurf.get_rect()
    nextRect.topleft = (WINDOWWIDTH - 120, 165)
    DISPLAYSURF.blit(nextSurf, nextRect)

    nextSurf = BASICFONT.render('|                  |', True, TEXTCOLOR)
    nextRect = nextSurf.get_rect()
    nextRect.topleft = (WINDOWWIDTH - 120, 180)
    DISPLAYSURF.blit(nextSurf, nextRect)

    nextSurf = BASICFONT.render('|                  |', True, TEXTCOLOR)
    nextRect = nextSurf.get_rect()
    nextRect.topleft = (WINDOWWIDTH - 120, 195)
    DISPLAYSURF.blit(nextSurf, nextRect)

    nextSurf = BASICFONT.render('|                  |', True, TEXTCOLOR)
    nextRect = nextSurf.get_rect()
    nextRect.topleft = (WINDOWWIDTH - 120, 210)
    DISPLAYSURF.blit(nextSurf, nextRect)

    nextSurf = BASICFONT.render('=========', True, TEXTCOLOR)
    nextRect = nextSurf.get_rect()
    nextRect.topleft = (WINDOWWIDTH - 120, 225)
    DISPLAYSURF.blit(nextSurf, nextRect)
    drawPiece(piece, pixelx=WINDOWWIDTH-114, pixely=130)`

위에 기술한 버튼 클릭시의 기능들을 게임화면에 표시 , 게임화면에 현재시간표시

    `def drawStatus(score, level):
    now = datetime.datetime.now()
    nowTime = now.strftime('%H:%M:%S')

    timeSurf = BASICFONT.render('Time: %s' % nowTime, True, TEXTCOLOR)
    timeRect = timeSurf.get_rect()
    timeRect.topleft = (WINDOWWIDTH - 170, 30)
    DISPLAYSURF.blit(timeSurf, timeRect)

    scoreSurf = BASICFONT.render('Score: %s' % score, True, TEXTCOLOR)
    scoreRect = scoreSurf.get_rect()
    scoreRect.topleft = (WINDOWWIDTH - 170, 60)
    DISPLAYSURF.blit(scoreSurf, scoreRect)

    levelSurf = BASICFONT.render('Level: %s' % level, True, TEXTCOLOR)
    levelRect = levelSurf.get_rect()
    levelRect.topleft = (WINDOWWIDTH - 170, 90)
    DISPLAYSURF.blit(levelSurf, levelRect)

    useSurf = BASICFONT.render('    ^        : Shift', True, TEXTCOLOR)
    useRect = useSurf.get_rect()
    useRect.topleft = (WINDOWWIDTH - 195, 300)
    DISPLAYSURF.blit(useSurf, useRect)

    useSurf = BASICFONT.render('<      >    : Left / Right', True, TEXTCOLOR)
    useRect = useSurf.get_rect()
    useRect.topleft = (WINDOWWIDTH - 195, 325)
    DISPLAYSURF.blit(useSurf, useRect)

    useSurf = BASICFONT.render('    V        : Slow down', True, TEXTCOLOR)
    useRect = useSurf.get_rect()
    useRect.topleft = (WINDOWWIDTH - 195, 350)
    DISPLAYSURF.blit(useSurf, useRect)

    useSurf = BASICFONT.render('Space : Fast down', True, TEXTCOLOR)
    useRect = useSurf.get_rect()
    useRect.topleft = (WINDOWWIDTH - 195, 375)
    DISPLAYSURF.blit(useSurf, useRect)

    useSurf = BASICFONT.render('R : Restart', True, TEXTCOLOR)
    useRect = useSurf.get_rect()
    useRect.topleft = (WINDOWWIDTH - 195, 400)
    DISPLAYSURF.blit(useSurf, useRect)

    useSurf = BASICFONT.render('P : Paused', True, TEXTCOLOR)
    useRect = useSurf.get_rect()
    useRect.topleft = (WINDOWWIDTH - 195, 425)
    DISPLAYSURF.blit(useSurf, useRect)

    useSurf = BASICFONT.render('ESC : Quit', True, TEXTCOLOR)
    useRect = useSurf.get_rect()
    useRect.topleft = (WINDOWWIDTH - 195, 450)
    DISPLAYSURF.blit(useSurf, useRect)

    useSurf = BASICFONT.render('Q : Pause Music / UnPause Music', True, TEXTCOLOR)
    useRect = useSurf.get_rect()
    useRect.topleft = (0, 0)
    DISPLAYSURF.blit(useSurf, useRect)

    useSurf = BASICFONT.render('0 : Volume Up', True, TEXTCOLOR)
    useRect = useSurf.get_rect()
    useRect.topleft = (0, 25)
    DISPLAYSURF.blit(useSurf, useRect)

    useSurf = BASICFONT.render(' - : Volume Down', True, TEXTCOLOR)
    useRect = useSurf.get_rect()
    useRect.topleft = (0, 50)
    DISPLAYSURF.blit(useSurf, useRect)`

* 맨위에 선언된 datetime.datetime.now()를 통해서 현재시간을 출력했고 Surf에는 화면에 표시하고자 하는 text와 textcolor을 설정하고 True값을 주면서 화면에 계속해서 보이게 해줍니다. Rect에는 이 text가 어느 좌표에 표시하는지 알려주는 값입니다. 그리고 이 값을 화면을 가리키는 DISPLAYSURF에 blit명령어를 통해서 Surf와 Rect값을 주면 화면에 표시가 됩니다.

===============================================================

![](http://postfiles8.naver.net/MjAxNzA2MTRfMzcg/MDAxNDk3NDE2MjEwNTE2.IQVehzpjG-K3Ar5E0f2UQHziWCq9shn2PT2BUCsIypsg.on3SRC7zAanVSGoA6lFIL03xVZj6N4C6bnYExWtVvF0g.PNG.dhrudtn7187/noname03.png?type=w3)

P클릭시 게임 일시정지 아무키나 클릭시 게임 시작

                 `if (event.key == K_p):
                    pygame.mixer.music.pause()
                    showTextScreen('Paused', BIGFONT, BASICFONT, TEXTCOLOR, TEXTSHADOWCOLOR)
                    if play == 0:
                        pygame.mixer.music.unpause()
                    lastFallTime = time.time()
                    lastMoveDownTime = time.time()
                    lastMoveSidewaysTime = time.time()`

* P의 키값을 받으면 음악도 멈추고 showTextScreen으로 Paused라는 text를 뛰우며 아무키나 클릭이 되기 전까지는 화면이 정지되어 있다가 아무키라도 눌리면 정지가 풀리는데 이 때 정지될 때의 시간과 현재의 시간이 다르므로 사간을 재설정을 해줍니다.

===============================================================

![](http://postfiles10.naver.net/MjAxNzA2MTRfNzYg/MDAxNDk3NDE5NDUwMTIz.tAx9Dh7WnwMfEpE0t2XNuhWQM6OA9nL38HEYGT_3MRwg.YYNuO5_ddAHksrFV40GdMXgRAMfJsxxTc3F0kTDQChYg.PNG.dhrudtn7187/noname04.png?type=w3)

블럭이 충돌이 되서 움직이지 못하면 블럭색깔이 회색으로 변경

         `if time.time() - lastFallTime > fallFreq:
            if not isValidPosition(board, fallingPiece, adjY=1):
                fallingPiece['color'] = 7
                addToBoard(board, fallingPiece)
                score += removeCompleteLines(board)`

* isValidPosition을 통해서 충돌검사를 하는데 충돌이 된다면 충돌된 떨어지는 블럭 fallingPiece의 color값을 회색으로 변경합니다.

===============================================================

![](http://postfiles9.naver.net/MjAxNzA2MTRfMTAz/MDAxNDk3NDIwMDgwMTc5.hACSLg0-3b57JXgcjCA0762ae3khucYN1dUtPymo4TAg.ZLFL2JsYKrNHIMB-8rBwWUhigJXCoRDbc3JHXMbXQ_cg.PNG.dhrudtn7187/noname05.png?type=w3)

![](http://postfiles13.naver.net/MjAxNzA2MTRfMjE1/MDAxNDk3NDIwMDgxNTYz.G7uiTfll1_pwH5rCOd5Xv9sQdZm9MbQJJbAQXgOGbQsg.Dr8b742JgpJ1YYLWikQf_kCmKl_Qhv5Gjr9pZruBYB0g.PNG.dhrudtn7187/noname06.png?type=w3)

![](http://postfiles6.naver.net/MjAxNzA2MTRfMTgg/MDAxNDk3NDIwMDgyMTgx.ohYB_9Jsk-F-oy_Htdgnblx6Aze8W_fU8BQKtve6mxMg.odgPMW5a_HqbazWiT6iXcOPwQCcQYmRYDvj5gVFXQMcg.PNG.dhrudtn7187/noname07.png?type=w3)

![](http://postfiles10.naver.net/MjAxNzA2MTRfNjEg/MDAxNDk3NDIwMDgyNTY1.YNpcnq5aiQGqsymIrYqMOopBOU3K9VH3IbkP9tiI2zQg.nzNbBElSaR77uLZXWlOrUP7-p_ZNddJbbM9t6lY4yLsg.PNG.dhrudtn7187/noname08.png?type=w3)

P를 3번이상 클릭시 특정이벤트 발생

                  `hole += 1
                    if hole >= 3:
                        pygame.mixer.music.stop()
                        zzz = pygame.mixer.Sound('smile.wav')
                        zzz.play()
                        DISPLAYSURF.blit(Img, [0, 0])
                        showTextScreen1('Press a Enter',BIGFONT,RED,WHITE)
                        DISPLAYSURF.blit(Img2, [0, 0])
                        showTextScreen1('One More Press a Enter',MIDDLE,RED,WHITE)
                        DISPLAYSURF.blit(Img3, [0, 0])
                        showTextScreen2('Big Fish!!!',BIGFONT,RED,WHITE)`

                        * showtextScreen과 1의 차이점

                        `while checkForKeyPress() != 13:
                             pygame.display.update()
                             FPSCLOCK.tick()`

                        * showtextScreen2와 다른 showTextScreen과의 차이점

                        `fff =  pygame.mixer.Sound('fish.wav')
                         fff.play()
                         seconds = 0
                         while checkForKeyPress() == None:
                                seconds += 1
                                pygame.display.update()
                                FPSCLOCK.tick()
                                if seconds == 200:
                                  url = 'www.kangtaegong.com'
                                  webbrowser.open(url)
                                  terminate()`

* P값이 입력받을 때마다 hole이라는 값을 계속해서 증가시키는데 그 값이 3이상이 되버리면 음악이 정지되면서 zzz에 저장된 효과음을 재생하고 위에 첫번째 사진에 해당되는 Img가 화면에 나타나면서 showTextScreen1을 통해서 text를 보여주는데 이때 showTextScreen과 다른 점은 1은 enter키를 제외하고는 아무키를 눌러도 반응하지 않게 설정되어 있습니다. 그래서 다시 enter키를 누르면 다음 사진인 위에서 두번째 사진 Img2가 나오고 똑같이 enter키를 제외하면 작동하지 않습니다. 다시 enter키를 입력받으면 위에 세번째 그림인 Img3가 나오는데 이 때 실행되는 showTextScreen2도 다른 showTextScreen과 다른데 이 때는 다른 효과음이 재생되는 것과 동시에 화면에 아무입력이 없는 시간이 seconds라는 변수가 1씩증가하다가 같아진다면 지정한 url을 브라우저에 띄우고 terminate()라는 종료함수로 게임을 종료시켜버립니다.


