#!/usr/bin/env python
import json
import time
import datetime
import logging
import pandas as pd
import pymysql as pm
from datetime import datetime
from elasticsearch import Elasticsearch

es = Elasticsearch('172.31.221.204:9200')

def initLogging(logFilename):
    logging.basicConfig(
                    level    = logging.INFO, #DEBUG  WARN
                    format   = '%(asctime)s LINE %(lineno)-4d  %(levelname)-8s %(message)s',
                    datefmt  = '%m-%d %H:%M:%S',
                    filename = logFilename,
                    filemode = 'a')   # a 追加  w 覆盖
    streamhandler = logging.StreamHandler()
    streamhandler.setLevel(logging.INFO)
    formatter = logging.Formatter('%(asctime)s LINE %(lineno)-4d : %(levelname)-8s %(message)s')
    streamhandler.setFormatter(formatter)
    logging.getLogger('').addHandler(streamhandler)

def search(Userid,ContenType):
    page = es.search(
            index='device',
            doc_type='mongobean',
            size = 10000,
            body={'query':
                        {'bool':
                            {'must':[{'match':{ "userid": Userid } },
                            {'match':{ "type": ContenType } }]
                                    }}})
    num = len(page['hits']['hits'])
    if num ==0:
        result=[]
    elif num >0:
        data = pd.DataFrame({})
        i = 0
        tmp=''
        for i in range(num):
            try:
                tmpstr = page['hits']['hits'][i]['_source']['content']
                tmp = '[' +tmp.strip('[]') +','+tmpstr.strip('[]') + ']'
            except Exception as e:
                logging.error("pingjie%s %s %s %s"%(type(e).__name__,e,Userid,i))
                continue
        #拼接后转成DataFram
        tmp1= tmp.strip('[,]')
        tmp2 = '[' + tmp1 + ']'
        data = pd.read_json(tmp2)

        #获取用户每条记录时间
        data_gettime = pd.DataFrame({})
        for i in range(num):
            try:
                for j in range(len(pd.read_json(page['hits']['hits'][i]['_source']['content']))):
                    data_gettime=data_gettime.append(pd.DataFrame([page['hits']['hits'][i]['_source']['createtime']]))
            except Exception as e:
                data_gettime=data_gettime.append(pd.DataFrame([page['hits']['hits'][i]['_source']['createtime']]))
                logging.error("shijian%s %s %s %s %s"%(type(e).__name__,e,Userid,i,j))
                continue

        data_gettime['receive_time']=pd.to_datetime(data_gettime['$date'],format='%Y-%m-%d %H:%M:%S')

        df1 = data
        df2 = data_gettime
        #修改索引，从0开始编号
        df1 = df1.reset_index(drop=True)
        df2 = df2.reset_index(drop=True)
        #将用户记录获取时间传入df
        df1['receive_time'] = df2['receive_time']
        result = df1
    return result

def compute_tongxunlu(input):  #input=search(Userid,ContenType=3)
    df = input
    #联系人按人名去重总数,count（distinct（通讯录联系人名）)
    data1 = df['name'].duplicated().value_counts()[0]
    #联系人总数,count(通讯录联系人名)
    data2 = df['name'].count()
    #联系人按电话号码去重总数,count（distinct（通讯录联系人电话号码）)
    data3 = df['phone'].duplicated().value_counts()[0]
    temp = {'dif_name' :[data1],
            'name'     :[data2],
            'dif_phone':[data3]}
    data = pd.DataFrame(temp,columns=['dif_name','name','dif_phone'])
    return data

def contact_match(input,Userid):  #输入input=user_know()全部信息; Userid用户id
    #所有联系人信息 df
    df = input
    #Userid用户对应的联系人信息 df1
    df1 = df[df['userid']== Userid]
    df1['phone']=df1['phone'].apply(pd.to_numeric)
    #用户对应的通话记录 df2
    df2 = search(Userid,ContenType=2)
    #用户联系人通话记录匹配 data,ValueError: can not merge DataFrame with instance of type <class 'list'>
    data = pd.merge(df2,df1,on=['phone'],how='left')
    return data

def compute_tonghua_know(input): #Input = contact_match(input,Userid)
    df = input
    #新增列time,time_h，time_d
    df['time'] = pd.to_datetime(df['calltime'], format='%Y-%m-%d %H:%M:%S')
    df['time_h'] = df['time'].dt.hour
    df['time_d'] = df['time'].dt.day
    ######################
    #用户联系人通话记录计算
    ####################
    #所填联系人为常用联系人的通话时长占比:sum（家人，朋友，同事通话时长）/（总通话时长+1）
    num1 = df[(df['dialtype']==2)& (df['contacttype']==4)]['duration'].sum()
    num2 = df[(df['dialtype']==2)&(df['contacttype']==6)]['duration'].sum()
    num3 = df[(df['dialtype']==2)&(df['contacttype']==7)]['duration'].sum()
    num4 = (df[df['dialtype']==2]['duration'].sum()+1)
    data1 = (num1 + num2 + num3)/num4
    #所填联系人为常用联系人的通话次数占比:sum（家人，朋友，同事通话次数）/（总通话次数+1）
    num5 = df[(df['dialtype']==2) & (df['contacttype']==4)]['phone'].count()
    num6 = df[(df['dialtype']==2) & (df['contacttype']==6)]['phone'].count()
    num7 = df[(df['dialtype']==2) & (df['contacttype']==7)]['phone'].count()
    num8 = (df[df['dialtype']==2]['phone'].count()+1)
    data2 = (num5 + num6 + num7)/num8
    #所填联系人为家人的通话次数占比:家人通话次数/（总通话次数+1）
    num9 = df[(df['dialtype']==2) & (df['contacttype']==4)]['phone'].count()
    num10 = (df[df['dialtype']==2]['phone'].count() + 1)
    data3 = num9/num10
    #所填联系人为朋友的通话平均时长:朋友通话时长/（朋友通话次数+1）（秒）
    num11 = df[(df['dialtype']==2) & (df['contacttype']==6)]['duration'].sum()
    num12 = df[(df['dialtype']==2) & (df['contacttype']==6)]['phone'].count()
    data4 = num11/num12

    temp = {'freq_contact_len_pct'     :[data1],
            'freq_contact_cnt_pct'     :[data2],
            'relatives_call_cnt_pct'   :[data3],
            'friend_percall_len'       :[data4]}
    data = pd.DataFrame(temp,columns=['freq_contact_len_pct','freq_contact_cnt_pct','relatives_call_cnt_pct','friend_percall_len'])
    return data

def compute_tonghua(input):  #input=search(Userid,ContenType=2)
    #calltype 拨打类型 1拨打 2接听; dialtype 通话类型 1未接 2已接
    df = input
    #新增列time,time_h，time_d
    df['time'] = pd.to_datetime(df['calltime'], format='%Y-%m-%d %H:%M:%S')
    df['time_h'] = df['time'].dt.hour
    df['time_d'] = df['time'].dt.day
    ####################################################
    ##中银字段计算
    #通话平均时长:总通话时长/（总通话次数+1）
    data1 = df[df['dialtype']==2]['duration'].sum()/(df[df['dialtype']==2]['phone'].count() + 1)
    #1月内短通话数:通话时长>0 &通话时长<60（秒）,获取时间-通话时间<=30（天）
    data2 = df[(df['duration'] >0) & (df['duration'] <60) & ((df['receive_time']-df['time']).dt.days <30)]['phone'].count()
    #3月内呼入短通话数:通话时长>0 &通话时长<60（秒）,获取时间-通话时间<=90,呼入
    data3 = df[(df['duration'] >0) & (df['duration'] <60) & ((df['receive_time']-df['time']).dt.days <90) & (df['calltype'] == 2)]['phone'].count()
    #7天呼出中通话号码比例:通话时长>=60 & 通话时长<300,获取日期-通话日期<=7,呼出,按电话号码去重,7天内呼出中通话号码数/7天内总呼出通话号码数
    data4 = df[(df['duration'] >=60) & (df['duration'] <300) & ((df['receive_time']-df['time']).dt.days <7) & (df['calltype'] == 1)] ['phone'].duplicated().value_counts()[0]/(df[((df['receive_time']-df['time']).dt.days <7) & (df['calltype'] ==1)]['phone'].duplicated().value_counts()[0])
    #7天短通话号码数:通话时长>0 &通话时长<60（秒）,获取日期-通话日期<=7,按电话号码去重
    data5 = df[(df['duration'] >0) & (df['duration'] <60) & ((df['receive_time']-df['time']).dt.days<7)]['phone'].duplicated().value_counts()[0]
    #3月内呼入通话数:获取时间-通话时间<=90,通话类型：呼入
    data6 = df[((df['receive_time']-df['time']).dt.days <90) & (df['calltype'] == 2)]['phone'].count()
    #7天短通话数:通话时长>0 &通话时长<60（秒）,获取时间-通话时间<=7
    data7 = df[(df['duration'] >0) & (df['duration'] <60) & ((df['receive_time']-df['time']).dt.days <7)]['phone'].count()
    #1月内呼入短通话数:1.通话时长>0 &通话时长<60（秒）2.获取时间-通话时间<=30,3.通话类型：呼入
    data8 = df[(df['duration'] >0) & (df['duration'] <60) & ((df['receive_time']-df['time']).dt.days <30) & (df['calltype'] == 2)]['phone'].count()
    #7天全部联系号码数（去重）:1.获取日期-通话日期<=7,2.按电话号码去重
    data9 = df[((df['receive_time']-df['time']).dt.days<7)]['phone'].duplicated().value_counts()[0]
    #通话总次数:1.通话总次数
    data10 = df['phone'].count()
    #7天呼入中通话号码数比例:1.中通话定义：通话时长>=60 & 通话时长<300,2.7天内定义：获取日期-通话日期<=7,3.通话类型：呼入,4.按电话号码去重,5.7天内呼入中通话号码数/7天内呼入总通话号码数
    data11 = df[(df['duration'] >=60) & (df['duration'] <300) & ((df['receive_time']-df['time']).dt.days <7) & (df['calltype'] == 2)] ['phone'].duplicated().value_counts()[0]/(df[((df['receive_time']-df['time']).dt.days <7) & (df['calltype'] ==2)]['phone'].duplicated().value_counts()[0])
    #3月内呼入短通话号码数比例:1.短通话定义：通话时长>0 &通话时长<60（秒）,2.3月内定义：获取日期-通话日期<=90,3.通话类型：呼入,4.按电话号码去重,5.3月内呼入短通话号码数/3月内呼入总通话号码数
    data12 = df[(df['duration'] >0) & (df['duration'] <60) & ((df['receive_time']-df['time']).dt.days <90) & (df['calltype'] == 2)] ['phone'].duplicated().value_counts()[0]/(df[((df['receive_time']-df['time']).dt.days <90) & (df['calltype'] ==2)]['phone'].duplicated().value_counts()[0])
    #6月内呼入短通话号码数比例,1.短通话定义：通话时长>0 &通话时长<60（秒）,2.6月内定义：获取日期-通话日期<=180,3.通话类型：呼入,4.按电话号码去重,5.6月内呼入短通话号码数/6月内呼入总通话号码数
    data13 = df[(df['duration'] >0) & (df['duration'] <60) & ((df['receive_time']-df['time']).dt.days <180) & (df['calltype'] == 2)] ['phone'].duplicated().value_counts()[0]/(df[((df['receive_time']-df['time']).dt.days <180) & (df['calltype'] ==2)]['phone'].duplicated().value_counts()[0])
    #1月内短通话比例:1.短通话定义：通话时长>0 &通话时长<60（秒）,2.1月内定义：获取日期-通话日期<=30,3.1月内短通话数/1月内总通话数
    data14 = df[(df['duration'] >0) & (df['duration'] <60) & ((df['receive_time']-df['time']).dt.days <30)] ['phone'].count()/df[((df['receive_time']-df['time']).dt.days <30)] ['phone'].count()
    #7天短通话比例:1.短通话定义：通话时长>0 &通话时长<60（秒）,2.7天内定义：获取日期-通话日期<=7,3.7天内短通话数/7天内总通话数
    data15 = df[(df['duration'] >0) & (df['duration'] <60) & ((df['receive_time']-df['time']).dt.days <7)] ['phone'].count()/df[((df['receive_time']-df['time']).dt.days <7)] ['phone'].count()
    #1月内中通话号码数比例:1.中通话定义：通话时长>=60 & 通话时长<300,2.1月内定义：获取日期-通话日期<=30,3.按电话号码去重,4.1月内中通话号码数/1月内总通话号码数
    data16 = df[(df['duration'] >=60) & (df['duration'] <300) & ((df['receive_time']-df['time']).dt.days <30)] ['phone'].duplicated().value_counts()[0]/(df[((df['receive_time']-df['time']).dt.days <30) ]['phone'].duplicated().value_counts()[0])
    #1月内呼入中通话比例:1.中通话定义：通话时长>=60 & 通话时长<300,2.1月内定义：获取日期-通话日期<=30,3.通话类型：呼入,4.1月内呼入中通话数/1月内呼入总通话数
    data17 = df[(df['duration'] >=60) & (df['duration'] <300) & ((df['receive_time']-df['time']).dt.days <30) & (df['calltype'] == 2)] ['phone'].count()/(df[((df['receive_time']-df['time']).dt.days <30) & (df['calltype'] ==2)]['phone'].count())
    #通话总时长:sum(通话时长)
    data18 = df[df['dialtype']==2]['duration'].sum()
    #6月内中通话比例:1.中通话定义：通话时长>=60 & 通话时长<300,2.6月内定义：获取日期-通话日期<=180,3.6月内中通话数/6月内总通话数
    data19 = df[(df['duration'] >=60) & (df['duration'] <300) & ((df['receive_time']-df['time']).dt.days <180)] ['phone'].count()/df[((df['receive_time']-df['time']).dt.days <180)] ['phone'].count()
    #7天中通话号码数比例:1.中通话定义：通话时长>=60 & 通话时长<300,2.7天内定义：获取日期-通话日期<=7,3.按电话号码去重,4.7天内中通话号码数/7天内总通话号码数
    data20 = df[(df['duration'] >=60) & (df['duration'] <300) & ((df['receive_time']-df['time']).dt.days <7)] ['phone'].duplicated().value_counts()[0]/(df[((df['receive_time']-df['time']).dt.days <7) ]['phone'].duplicated().value_counts()[0])
    #7天呼入短通话数:1.获取时间-通话时间<=7,2.通话时长>0 &通话时长<60（秒）,3.通话类型：呼入
    data21 = df[(df['duration'] >0) & (df['duration'] <60) & ((df['receive_time']-df['time']).dt.days <7) & (df['calltype'] == 2)]['phone'].count()
    #1月内总通话数:1.获取时间-通话时间<=30
    data22 = df[((df['receive_time']-df['time']).dt.days <30)]['phone'].count()
    #1月内中通话比例,1.中通话定义：通话时长>=60 & 通话时长<300,2.1月内定义：获取日期-通话日期<=30,3.1月内中通话数/1月内总通话数
    data23 = df[(df['duration'] >=60) & (df['duration'] <300) & ((df['receive_time']-df['time']).dt.days <30)] ['phone'].count()/df[((df['receive_time']-df['time']).dt.days <30)] ['phone'].count()
    #7天呼出短通话号码数:1.获取时间-通话时间<=7,2.通话类型：呼出,3.按电话号码去重
    data24 = df[((df['receive_time']-df['time']).dt.days <7) & (df['calltype'] == 1)]['phone'].duplicated().value_counts()[0]
    #1月内呼入短通话号码数:1.获取时间-通话时间<=30,2.通话类型：呼入,3.按电话号码去重
    data25 = df[((df['receive_time']-df['time']).dt.days <30) & (df['calltype'] == 2)]['phone'].duplicated().value_counts()[0]
    #返回计算变量值
    temp = {'percall_len'                   :[data1],
            'm1_all_num_of_short_call'      :[data2],
            'm3_in_num_of_short_call'       :[data3],
            'd7_out_num_of_mid_cell_ratio'  :[data4],
            'd7_all_num_of_short_cell'      :[data5],
            'm3_in_num_of_call'             :[data6],
            'd7_all_num_of_short_call'      :[data7],
            'm1_in_num_of_short_call'       :[data8],
            'd7_all_num_of_diff_num'        :[data9],
            'call_cnt'                      :[data10],
            'd7_in_num_of_mid_cell_ratio'   :[data11],
            'm3_in_num_of_short_cell_ratio' :[data12],
            'm6_in_num_of_short_cell_ratio' :[data13],
            'm1_all_num_of_short_call_ratio':[data14],
            'd7_all_num_of_short_call_ratio':[data15],
            'm1_all_num_of_mid_cell_ratio'  :[data16],
            'm1_in_num_of_mid_call_ratio'   :[data17],
            'call_len'                      :[data18],
            'm6_all_num_of_mid_call_ratio'  :[data19],
            'd7_all_num_of_mid_cell_ratio'  :[data20],
            'd7_in_num_of_short_call'       :[data21],
            'm1_all_num_of_call'            :[data22],
            'm1_all_num_of_mid_call_ratio'  :[data23],
            'd7_out_num_of_short_cell'      :[data24],
            'm1_in_num_of_short_cell'       :[data25]}
    data = pd.DataFrame(temp,columns=['percall_len','m1_all_num_of_short_call','m3_in_num_of_short_call','d7_out_num_of_mid_cell_ratio','d7_all_num_of_short_cell','m3_in_num_of_call','d7_all_num_of_short_call','m1_in_num_of_short_call','d7_all_num_of_diff_num','call_cnt','d7_in_num_of_mid_cell_ratio','m3_in_num_of_short_cell_ratio','m6_in_num_of_short_cell_ratio','m1_all_num_of_short_call_ratio','d7_all_num_of_short_call_ratio','m1_all_num_of_mid_cell_ratio','m1_in_num_of_mid_call_ratio','call_len','m6_all_num_of_mid_call_ratio','d7_all_num_of_mid_cell_ratio','d7_in_num_of_short_call','m1_all_num_of_call',
    'm1_all_num_of_mid_call_ratio','d7_out_num_of_short_cell','m1_in_num_of_short_cell'])
    return data

##读取注册userid对应联系人信息
def readmysql():
    db = pm.connect(host ='172.31.221.216',port = 3306,user ='fk_jerryyu',passwd = '4RJIN4JNztc7A',db = 'sinaif',charset='utf8')
    cursor = db.cursor()
    sql_contact = "select distinct(accountid) from sinaif.t_user_productrel where date(regtime)>20180101 limit 30000;"
    Userid= pd.read_sql(sql_contact,db)
    db.close()
    return Userid

##读取申请用户对应联系人信息
def user_know():
    db = pm.connect(host ='172.31.221.216',port = 3306,user ='fk_jerryyu',passwd = '4RJIN4JNztc7A',db = 'sinaif',charset='utf8')
    cursor = db.cursor()
    sql_know= "select distinct(contactphone) as phone,userid,contacttype from sinaif.t_credit_contact where date(createtime)>20180101 limit 100;"
    user_know= pd.read_sql(sql_know,db)
    db.close()
    return user_know

##遍历计算用户通话记录
def scan_tonghua(userid):
    Id = userid
    data_tonghua = pd.DataFrame({})
    Idinfo = pd.DataFrame(index=Id['accountid'])
    #当某用户数据异常，则跳出
    for Userid in Idinfo.index:
        logging.info('start userid_tonghua: %s'%Userid)
        ContenType = 2
        try:
            content = search(Userid,ContenType)
            if (len(content) >0):
                input = content
                df = compute_tonghua(input)
                df['userid'] = Userid
            else:
                df = []
            data_tonghua = data_tonghua.append(pd.DataFrame(df))
        except Exception as e:
            logging.error('tonghua%s %s %s'%(type(e).__name__,e,Userid))
            continue
    return data_tonghua

##遍历计算用户通讯录
def scan_tongxunlu(userid):
    Id = userid
    data_tongxunlu = pd.DataFrame({})
    Idinfo = pd.DataFrame(index=Id['accountid'])
    #当某用户数据异常，则跳出
    for Userid in Idinfo.index:
        logging.info('start userid_tongxunlu: %s'%Userid)
        ContenType = 3
        try:
            content = search(Userid,ContenType)
            if (len(content) >0):
                input = content
                df = compute_tongxunlu(input)
                df['userid'] = Userid
            else:
                df = []
            data_tongxunlu = data_tongxunlu.append(pd.DataFrame(df))
        except Exception as e:
            logging.error('tongxunlu%s %s %s'%(type(e).__name__,e,Userid))
            continue
    return data_tongxunlu

##遍历计算用户联系人通话记录
def scan_tonghua_know(userid):
    Id = userid
    data_tonghua_know = pd.DataFrame({})
    #去重申请用户id
    Idinfo = pd.DataFrame(index=Id['userid'].drop_duplicates())
    #当某用户数据异常，则跳出
    for Userid in Idinfo.index:
        logging.info('start userid_tonghua_know: %s'%Userid)
        ContenType = 2
        try:
            input = userid
            #用户联系人DataFrame
            content = contact_match(input,Userid)
            if (len(content) >0):
                InPut = content
                df = compute_tonghua_know(InPut)
                df['userid'] = Userid
            else:
                df = []
            data_tonghua_know = data_tonghua_know.append(pd.DataFrame(df))
        except Exception as e:
            logging.error('tonghua_know%s %s %s'%(type(e).__name__,e,Userid))
            continue
    return data_tonghua_know

if __name__=='__main__':
    start1 = datetime.now()
    logFilename = "./jx%s.log"%(time.strftime("%m%d",time.localtime()))
    initLogging(logFilename)
    #所有注册用户userid
    userid = readmysql()
    #计算用户通话记录和通讯录
    res_tonghua = scan_tonghua(userid)
    res_tonghua.to_csv ('/home/jerryyu/jx_tonghua.csv')
    print('%s'%(datetime.now()-start1))

    start2 = datetime.now()
    res_tongxunlu = scan_tongxunlu(userid)
    res_tongxunlu.to_csv ('/home/jerryyu/jx_tongxunlu.csv')
    print('%s'%(datetime.now()-start2))

    #所有申请用户的联系人记录计算
    start3 = datetime.now()
    userid = user_know()
    res_tonghua_know = scan_tonghua_know(userid)
    res_tonghua_know.to_csv ('/home/jerryyu/jx_tonghua_know.csv')
    print('%s'%(datetime.now()-start3))
