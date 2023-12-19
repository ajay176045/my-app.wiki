Welcome to the my-app wiki!
    "targets": {
      "log_file": {
        "type": "File",
        "fileName": "${LogDirectory}\\${LogSubDirectory1}\\${machinename}_${ComponentName1}_${Environment}_NLog_${date:format=yyyyMMddHH}.log",
        "header": "#Date-Time|#Level|#Assembly-name|#Assembly-version|#IIS-Site-Name|#Windows-Identity|#CorrelationId|#ExternalPortalUserId|#OriginatingIP|#OriginatingURL|#InstitutionId|#DelegateInstitutionID|#PersonId|#Request-Method|#Request-Url|#CallSiteInfo|#Response-status|#Message|#Exception",
        "layout": "${longdate}|${uppercase:${level}}|${cbi-assembly-name}|${assembly-version:type=File}|${SiteName}|${cbi-authenticated-user}|${cbi-correlation-id}|${event-properties:ExternalPortalUserId}|${aspnet-request-ip}|${aspnet-item:variable=OriginatingURL}|${aspnet-item:variable=InstitutionId}|${aspnet-item:variable=DelegateInstitutionID}|${aspnet-item:variable=PersonId}|${aspnet-Request-Method}|${aspnet-Request-Url}|${callsite}|${when:when='${aspnet-response-statuscode}'=='':inner=-1:else=${aspnet-response-statuscode}}|${replace-newlines:replacement=:${message}}|${replace-newlines:replacement= - :${exception:format=ToString,StackTrace}}",
        "keepFileOpen": false,
        "concurrentWrites": true,
        "archiveAboveSize": 9000000
      },
      "event_log": {
        "type": "EventLog",
        "source": "${SiteName}",
        "eventId": "${event-properties:EventID}",
        "layout": "${longdate}|${uppercase:${level}}|${cbi-assembly-name}|${assembly-version:type=File}|${SiteName}|${cbi-authenticated-user}|${cbi-correlation-id}|${event-properties:ExternalPortalUserId}|${aspnet-request-ip}|${aspnet-item:variable=OriginatingURL}|${aspnet-item:variable=InstitutionId}|${aspnet-item:variable=DelegateInstitutionID}|${aspnet-item:variable=PersonId}|${aspnet-Request-Method}|${aspnet-Request-Url}|${callsite}|${when:when='${aspnet-response-statuscode}'=='':inner=-1:else=${aspnet-response-statuscode}}|${replace-newlines:replacement=:${message}}|${replace-newlines:replacement= - :${exception:format=ToString,StackTrace}}"
      }
    },
    "rules": [
      {
        "logger": "*",
        "minLevel": "Debug",
        "writeTo": "log_file"
      },
      {
        "logger": "*",
        "minLevel": "Error",
        "writeTo": "event_log"
      }
    ]
