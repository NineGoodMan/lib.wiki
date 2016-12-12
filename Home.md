### ### ## # # BOOL CNobu4App::GetSaveFolderPath(CString& path)
### ### ## # {
### ### ## # 	if ( !GetDocumentPath( path ) ) {
### ### ## # 		return FALSE;
### ### ## # 	}

### ### ## # 	CreateDirectory( path, NULL );
### ### ## # 	
### ### ## # 	TCHAR lastChar = path.GetAt( path.GetLength() - 1 );
### ### ## # 	if ( lastChar != _T('/') && lastChar != _T('\\') ) {
### ### ## # 		path += _T("/");
### ### ## # 	}
### ### ## # 	path.Replace(_T("/"), _T("\\"));
### ### ## # #ifdef _FOR_35TH_STEAM_
### ### ## # 	path += _T("Koei");
### ### ## # 	CreateDirectory( path, NULL );

### ### ## # 	path += _T("\\");
### ### ## # 	path += _T("35th");
### ### ## # 	CreateDirectory( path, NULL );

### ### ## # 	path += _T("\\");
### ### ## # 	path += _T("");
### ### ## # 	CreateDirectory( path, NULL );
### ### ## # 	path += _T("\\");
### ### ## # #else
### ### ## # 	path += _T("KOEI");
### ### ## # 	CreateDirectory( path, NULL );

### ### ## # 	path += _T("\\");
### ### ## # 	path += _T("Nobunaga4anniv");
### ### ## # 	CreateDirectory( path, NULL );
### ### ## # 	path += _T("\\");


### ### ## # #endif
### ### ## # 	return TRUE;
### ### ## # }

### ### ## # int	map_load(VOID)
### ### ## # {
### ### ## # 	LONG	offset ;
### ### ## # 	UCHAR	*p ;
### ### ## # 	FILE *hexdfd = fopen(g_lpszHexData,"rb");
### ### ## # 	offset = (LONG)(def_tnum * HMAPSIZE) ;
### ### ## # 	fseek(hexdfd, offset, SEEK_SET) ;
### ### ## # 	p = &hexvmap[0][0] ;
### ### ## # 	fread(p,sizeof(UCHAR),HMAPSIZE,hexdfd) ;
### ### ## # 	
### ### ## # 	offset += (LONG)MAPDATA ;
### ### ## # 	fseek(hexdfd, offset, SEEK_SET ) ;
### ### ## # 	p = &hexcmap[0][0] ;
### ### ## # 	fread(p,sizeof(UCHAR),HMAPSIZE,hexdfd) ;
### ### ## # 	
### ### ## # 	offset += (LONG)MAPDATA ;
### ### ## # 	fseek(hexdfd, offset, SEEK_SET ) ;
### ### ## # 	p = &hexpmap[0][0] ;
### ### ## # 	fread(p,sizeof(UCHAR),HMAPSIZE,hexdfd) ;
### ### ## # 	
### ### ## # 	offset = (LONG)MAPDATA*3+(LONG)(def_tnum*HXMAX) ;
### ### ## # 	fseek(hexdfd, offset, SEEK_SET ) ;
### ### ## # 	fread(&(hexkmap[0]),sizeof(UCHAR), HXMAX,hexdfd) ;
### ### ## # 	fclose(hexdfd);

### ### ## # #ifdef	_WINDOWS
### ### ## # 	if (def_tnum == 61) {	// 濡須口
### ### ## # 		UCHAR* p = &hexcmap[5][21];
### ### ## # 		*p &= ~H_CHIKEI;
### ### ## # 		*p |= H_HYAMA;
### ### ## # 	}
### ### ## # #endif	//_WINDOWS

### ### ## # 	return (int)def_tnum;
### ### ## # }

### ### ## # UINT	DSALL(UINT svnum)
### ### ## # {
### ### ## # 	char	fname[MAX_PATH];
### ### ## # 	UINT	i, size;
### ### ## # 	UCHAR	SaveBuf[69864 + 2176];
### ### ## # 	UCHAR	*chrp = SaveBuf;
### ### ## # 	UCHAR	*p;
### ### ## # 	FILE	*stream;

### ### ## # #ifdef MAKE_SN_DATA
### ### ## # 	// CString szSceDataFullPath;
### ### ## # 	// CString szSceDataFileName(g_lpszSceData);
### ### ## # 	// GetPathdata(szSceDataFullPath, szSceDataFileName);
### ### ## # 	// LPCSTR lpszSceDataFullPath = (LPCSTR)szSceDataFullPath;

### ### ## # 	wsprintf(fname, g_lpszSceData, svnum);
### ### ## # 	char msg[64];
### ### ## # 	wsprintf(msg, "シナリオ%dを上書きしてよろしいですか？", svnum);.
### ### ## # 	if (!inp_yn(msg)) {
### ### ## # 		return FALSE;
### ### ## # 	}
### ### ## # #else
### ### ## # #ifdef _SAN_30TH_
### ### ## # 	CString szSVDataFullPath;
### ### ## # 	CString szSVDataFileName(g_lpszSVData);
### ### ## # 	GetPathdata(szSVDataFullPath, szSVDataFileName);
### ### ## # 	LPCSTR lpszSVDataFullPath = (LPCSTR)szSVDataFullPath;

### ### ## # 	wsprintf(fname, lpszSVDataFullPath, svnum);
### ### ## # #else
### ### ## # 	wsprintf(fname, g_lpszSVData, svnum);
### ### ## # #endif
### ### ## # 	stream = fopen(fname,"rb");
### ### ## # 	if(stream != NULL){
### ### ## # 		fseek(stream, 0, SEEK_SET);
### ### ## # 		fread(SaveBuf, sizeof(UCHAR), 1, stream);
### ### ## # 		fclose(stream);
### ### ## # 		if (*chrp == SAVEDATA_ID){
### ### ## # 			if (!inp_yn("このデータに上書きしてよろしいですか？")) {
### ### ## # 				return FALSE;
### ### ## # 			}
### ### ## # 		}
### ### ## # 	}
### ### ## # 	if (cmdkunshu->hr_kno != NONE) {
### ### ## # 		gameflag |= STOPHOUROU;
### ### ## # 	}
### ### ## # #endif
### ### ## # 	chrp[SV_OK] = SAVEDATA_ID;
### ### ## # 	static SYSTEMTIME st;
### ### ## # 	GetLocalTime(&st);
### ### ## # 	chrp[SV_YEAR] = (UCHAR)(st.wYear % 100);
### ### ## # 	chrp[SV_MONTH] = (UCHAR)st.wMonth;
### ### ## # 	chrp[SV_DAY] = (UCHAR)st.wDay;
### ### ## # 	chrp[SV_HOUR] = (UCHAR)st.wHour;
### ### ## # 	chrp[SV_MINUT] = (UCHAR)st.wMinute;
### ### ## # 	chrp[SV_GYEAR] = year;
### ### ## # 	chrp[SV_GMONTH] = (UCHAR)(month + 1);
### ### ## # 	chrp[SV_TNUM] = gtoshinum(cmdtp);
### ### ## # 	chrp[SV_LEVEL] = (UCHAR)(gamelvl - 1);
### ### ## # 	chrp[SV_SCENARIO] = sinarionb;
### ### ## # #ifndef MAKE_SN_DATA
### ### ## # 	get_Bname(kunshubp);
### ### ## # 	p = chrp + SV_DAIBNAME;			// 識別子をスキップ
### ### ## # 	memcpy((LPSTR)p, namebuf, BNAMELEN);
### ### ## # #endif
### ### ## # 	p = chrp + PLAYER_SAVE_START;
### ### ## # 	p = Player_GetData(p);
### ### ## # 	for (i = 0; i < MAXBUSHOU; i++) {
### ### ## # 		p = bushou[i].GetData(p);
### ### ## # 	}
### ### ## # 	for (i = 0; i < MAXKUNSHU; i++) {
### ### ## # 		p = kunshu[i].GetData(p);
### ### ## # 	}
### ### ## # 	for (i = 0; i < MAXTOSHI; i++) {
### ### ## # 		p = toshidata[i].GetData(p); 
### ### ## # 	}
### ### ## # 	for (i = 0; i < MAXSENJYOU; i++) {
### ### ## # 		p = senjyou[i].GetData(p);
### ### ## # 	}
### ### ## # 	for (i = 0; i < MAXITEM; i++) {
### ### ## # 		p = itemdata[i].GetData(p);
### ### ## # 	}
### ### ## # 	for (i = 0; i < MAXTURN * MAXKUNI; i++) {
### ### ## # 		Lhdata[i].knp = (KUNDATA*)(Lhdata[i].knp ? Lhdata[i].knp - kunshu : MAXKUNSHU);
### ### ## # 	}
### ### ## # 	memcpy(p, Lhdata, sizeof(Lhdata));
### ### ## # 	for (i = 0; i < MAXTURN * MAXKUNI; i++) {
### ### ## # 		Lhdata[i].knp = (int)Lhdata[i].knp < MAXKUNSHU ? &kunshu[(int)Lhdata[i].knp] : NULL;
### ### ## # 	}
### ### ## # 	p += sizeof(Lhdata);
### ### ## # 	memcpy(p, Lhsdata, sizeof(Lhsdata));
### ### ## # 	p += sizeof(Lhsdata);
### ### ## # 	memcpy(p, Lhmapdata, sizeof(Lhmapdata));
### ### ## # 	p += sizeof(Lhmapdata);
### ### ## # #ifndef MAKE_SN_DATA
### ### ## # 	memcpy(p, NewBdata, sizeof(NBDATA) * MAXNBUSHOU);
### ### ## # 	p += sizeof(NBDATA) * MAXNBUSHOU;
### ### ## # #endif
### ### ## # 	size = p - chrp;
### ### ## # 	ASSERT(size <= sizeof(SaveBuf));
### ### ## # 	stream = fopen(fname,"wb");
### ### ## # 	if(stream != NULL){
### ### ## # 		fseek( stream, 0, SEEK_SET);
### ### ## # 		fwrite(SaveBuf,sizeof(char),size,stream);
### ### ## # 		fclose(stream);
### ### ## # 	}
### ### ## # #ifdef MAKE_SN_DATA
### ### ## # 	kprintf("シナリオ%dの作成を終了しました", svnum);
### ### ## # #else
### ### ## # 	kputs("セーブを終了しました");
### ### ## # 	gameflag &= ~STOPHOUROU;
### ### ## # #endif
### ### ## # 	return TRUE;
### ### ## # }

### ### ## # UINT	DLALL(UINT ldnum, BOOL fsavedata)
### ### ## # {
### ### ## # 	char	fname[MAX_PATH];
### ### ## # 	UCHAR	SaveBuf[69864 + 2176];
### ### ## # 	UCHAR	*p;

### ### ## # #ifdef _SAN_30TH_
### ### ## # 	CString szSVDataFullPath;
### ### ## # 	CString szSVDataFileName(g_lpszSVData);
### ### ## # 	GetPathdata(szSVDataFullPath, szSVDataFileName);
### ### ## # 	LPCSTR lpszSVDataFullPath = (LPCSTR)szSVDataFullPath;
### ### ## # #endif

### ### ## # 	// CString szSceDataFullPath;
### ### ## # 	// CString szSceDataFileName(g_lpszSceData);
### ### ## # 	// GetPathdata(szSceDataFullPath, szSceDataFileName);
### ### ## # 	// LPCSTR lpszSceDataFullPath = (LPCSTR)szSceDataFullPath;

### ### ## # #ifdef _SAN_30TH_
### ### ## # 	wsprintf(fname, fsavedata ? lpszSVDataFullPath : g_lpszSceData, ldnum);
### ### ## # #else
### ### ## # 	wsprintf(fname, fsavedata ? g_lpszSVData : g_lpszSceData, ldnum);
### ### ## # #endif
### ### ## # 	FILE *stream = fopen(fname,"rb");
### ### ## # 	if (stream == NULL) {
### ### ## # 		return FALSE;
### ### ## # 	}
### ### ## # 	fseek(stream, 0, SEEK_SET);
### ### ## # 	fread(SaveBuf, sizeof(UCHAR), sizeof(SaveBuf), stream);
### ### ## # 	fclose(stream);
### ### ## # 	if (SaveBuf[0] != SAVEDATA_ID) {
### ### ## # 		kputs("このデータは使用できません");
### ### ## # 		return FALSE;
### ### ## # 	}
### ### ## # 	p = Player_SetData(SaveBuf + PLAYER_SAVE_START, fsavedata);
### ### ## # 	int i = 0;
### ### ## # 	for (i = 0; i < MAXBUSHOU; i++) {
### ### ## # 		p = bushou[i].SetData(p);
### ### ## # 	}
### ### ## # 	for (i = 0; i < MAXKUNSHU; i++) {
### ### ## # 		p = kunshu[i].SetData(p);
### ### ## # 	}
### ### ## # 	for (i = 0; i < MAXTOSHI; i++) {
### ### ## # 		p = toshidata[i].SetData(p);
### ### ## # 	}
### ### ## # 	for (i = 0; i < MAXSENJYOU; i++) {
### ### ## # 		p = senjyou[i].SetData(p);
### ### ## # 	}
### ### ## # 	for (i = 0; i < MAXITEM; i++) {
### ### ## # 		p = itemdata[i].SetData(p);
### ### ## # 	}
### ### ## # 	memcpy(Lhdata, p, sizeof(Lhdata));
### ### ## # 	for (i = 0; i < MAXTURN * MAXKUNI; i++) {
### ### ## # 		Lhdata[i].knp = (int)Lhdata[i].knp < MAXKUNSHU ? &kunshu[(int)Lhdata[i].knp] : NULL;
### ### ## # 	}
### ### ## # 	p += sizeof(Lhdata);
### ### ## # 	memcpy(Lhsdata, p, sizeof(Lhsdata));
### ### ## # 	p += sizeof(Lhsdata);
### ### ## # 	memcpy(Lhmapdata, p, sizeof(Lhmapdata));
### ### ## # 	p += sizeof(Lhmapdata);
### ### ## # 	if (fsavedata) {
### ### ## # 		memcpy(NewBdata, p, sizeof(NBDATA) * MAXNBUSHOU);
### ### ## # 		p += sizeof(NBDATA) * MAXNBUSHOU;
### ### ## # 	}
### ### ## # 	UINT size = p - SaveBuf;
### ### ## # 	ASSERT(size <= sizeof(SaveBuf));
### ### ## # #ifndef	_WINDOWS
### ### ## # 	BGM.PlayStat((UINT)Player.GetNowBGM());
### ### ## # 	map_paint();
### ### ## # #else	//!_WINDOWS
### ### ## # 	if (!fsavedata) {
### ### ## # 		sinarionb = ldnum;
### ### ## # 	}
### ### ## # 	else {
### ### ## # 		taikino--;
### ### ## # 	}
### ### ## # 	memcpy((char *)(&taikibs), (char *)&taiki[sinarionb-1][taikino], taiki_size);
### ### ## # 	taikino++;
### ### ## # #endif	//!_WINDOWS
### ### ## # 	return TRUE;
### ### ## # }

#include "StdAfx.h"
#include <windows.h>
#include <windowsx.h>
#include <stdio.h>
#include <crtdbg.h>
#include	"defs.h"
#include	"gamedefs.h"
#include	"extern.h"
#include	"func.h"
#include	"sefunc.h"
#include	"sedefs.h"
#include	"music.h"
#include	"San3Frm.h"
#include	"San3View.h"
#include	"SetupDlg.h"

///////////////////////////////////
#include <windows.h>
#include <shlobj.h>
#pragma comment( lib, "shell32.lib")
#include <direct.h>
#include <errno.h>