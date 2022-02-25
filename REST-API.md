# API Endpoints

Limited information on these endpoint URLs was derived from `https://uscv2.naviensmartcontrol.com/Help`

All API endpoints are prefixed with `https://uscv2.naviensmartcontrol.com` (e.g. `https://uscv2.naviensmartcontrol.com/api/requestDeviceList`)

### userFindId
**POST** _api/userFindId_

### requestSubUserList
**POST** _api/requestSubUserList_

### userWithdrawalPush
**POST** _api/userWithdrawalPush_

### userChangeInfo
**POST** _api/userChangeInfo_	

### installerOTP
**POST** _api/installerOTP_	

### addNewDevice
**POST** _api/addNewDevice_	

### installerReOTP
**POST** _api/installerReOTP_	

### subUserWithdraw
**POST** _api/subUserWithdraw_

### userLogout
**POST** _api/userLogout_	

### requestDeviceList
**POST** _api/requestDeviceList_  
POST body must contain a userID and password parameter with the user's credentials in clear text (x-www-form-urlencoded)  

#### Sample Response   
```JSON
{
    "msg": "MAINUSER_DEVICELIST_SUCCESS",
    "data": "[{\"PID\":\"12345\",\"GID\":\"1234567891234567\",\"AID\":\"0\",\"UID\":\"12345\",\"PCD\":\"1\",\"State\":\"1\",\"HwRev\":\"\",\"SwRev\":\"\",\"ConnectionTime\":\"2/17/2022 1:36:13 AM\",\"ServerIP\":\"1.2.3.4\",\"ServerPort\":\"6001\",\"AName\":\"REMOTE\",\"CountryCD\":\"1\",\"NickName\":\"My_Navilink\",\"NickName2\":\"\",\"ZipCode\":\"12345\",\"TimeZone\":\"GMTM08:00\",\"DeviceInfo\":\"2\",\"InstallerInfo\":\"\",\"MainUserID\":\"myusername\",\"InstallerID\":\"\",\"isErrorAlarm\":\"1\",\"isETCAlarm\":\"1\"}]"
}
```

### deviceInfoChange
**POST** _api/deviceInfoChange_	

### subUserOTP
**POST** _api/subUserOTP_

### userDelDevice
**POST** _api/userDelDevice_	

### userChangePw
**POST** _api/userChangePw_

### userIdentify
**POST** _api/userIdentify_

### Values
**GET** _api/Values_  

**GET** _api/Values/{id}_  

**POST** _api/Values_  

**PUT** _api/Values/{id}_  

**DELETE** _api/Values/{id}_  


### deviceInfoRegister
**POST** _api/deviceInfoRegister_	

### userWithdrawal
**POST** _api/userWithdrawal_

### appVersion
**POST** _api/appVersion_	

### deviceNicknameChange
**POST** _api/deviceNicknameChange_	

### requestKweather
**POST** _api/requestKweather_	

### userLogin
**POST** _api/userLogin_	

### userChangeDeviceNickname
**POST** _api/userChangeDeviceNickname_	

### delegateAdministrator
**POST** _api/delegateAdministrator_	

### installerRegister
**POST** _api/installerRegister_	

### subUserJoin
**POST** _api/subUserJoin_	

### installerWithdraw
**POST** _api/installerWithdraw_	

### userPushUpdate
**POST** _api/userPushUpdate_	

### installerJoin
**POST** _api/installerJoin_	

### userIssueAuthkeyVerify
**POST** _api/userIssueAuthkeyVerify_	

### userJoinAuthkeyVerify
**POST** _api/userJoinAuthkeyVerify_	

### checkDeviceState
**POST** _api/checkDeviceState_	

### userIssueAuthKey
**POST** _api/userIssueAuthKey_	

### requestErrorList
**POST** _api/requestErrorList_	

### getPushAlarm
**POST** _api/getPushAlarm_	

### userAddSubID
**POST** _api/userAddSubID_	

### setPushAlarm
**POST** _api/setPushAlarm_	

### userJoin
**POST** _api/userJoin_	

### delDevice
**POST** _api/delDevice_