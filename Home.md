# Project#2 2014038059 오경수

## 상세설명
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

SCORE가 높아지다보면 LEVEL이 높아지는데 LEVEL이 높아지면 블럭의 떨어지는 속도 증가

    `def calculateLevelAndFallFreq(score):
    level = int(score / 10) + 1
    fallFreq = 0.40 - (level * 0.02)
    return level, fallFreq`

SCORE가 특정 범위안에 들어가면 블럭의 내려오는 속도 증가 및 다른 노래 재생

              `if score > 0 and score > dummy * 7 :
                    dummy += 1
                if score > 5 * dummy and score < 7 * dummy:
                    if musicplay == 0 and play == 0:
                        pygame.mixer.music.load('fire.mp3')
                        pygame.mixer.music.play(-1, 0.0)
                        musicplay += 1
                    level, fallFreq = calculateLevelAndFallFreq2(score)`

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

Q클릭시 음소거 다시 클릭시 음소거 해제

                 `elif (event.key == K_q):
                    if play == 0:
                        play = 1
                        pygame.mixer.music.pause()
                    else:
                        play = 0
                        pygame.mixer.music.unpause()`

R클릭시 첫 화면으로 가면서 게임 재시작 가능

                 `if (event.key == K_r):
                    pygame.mixer.music.stop()
                    return main()`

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

===============================================================

![](http://postfiles10.naver.net/MjAxNzA2MTRfNzYg/MDAxNDk3NDE5NDUwMTIz.tAx9Dh7WnwMfEpE0t2XNuhWQM6OA9nL38HEYGT_3MRwg.YYNuO5_ddAHksrFV40GdMXgRAMfJsxxTc3F0kTDQChYg.PNG.dhrudtn7187/noname04.png?type=w3)

블럭이 충돌이 되서 움직이지 못하면 블럭색깔이 회색으로 변경

         `if time.time() - lastFallTime > fallFreq:
            if not isValidPosition(board, fallingPiece, adjY=1):
                fallingPiece['color'] = 7
                addToBoard(board, fallingPiece)
                score += removeCompleteLines(board)`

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