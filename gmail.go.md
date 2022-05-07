```go
package main

import (
    "fmt"
    "strings"

    "go.uber.org/zap/zapcore"

    "github.com/autobots/touchbase/configs"
    "github.com/autobots/touchbase/constants"
    "github.com/autobots/touchbase/gcpclients"
    log "github.com/autobots/touchbase/logger"
    "github.com/autobots/touchbase/touchbasemanager"
)

func main() {
    logger := log.New(constants.ConsoleFormat, zapcore.DebugLevel.String(), true)
    configs.InitLogger(logger)
    gcpclients.InitLogger(logger)
    touchbasemanager.InitLogger(logger)

    configs.ParseConfig(".touchbase", "config")
    resumeFileName := configs.Config.User.Resume[strings.LastIndex(configs.Config.User.Resume, constants.ForwardSlashSeparator)+1:]
    fmt.Println(resumeFileName)
    /*prof, err := gcpclients.SendEmailWithAttachment()
      if err != nil {
          logger.GetLogger().Fatal("", log.TouchBaseError(&types.Log{
              Reason: err.Error(),
          }))
      }
      fmt.Println(prof.ServerResponse)*/
}


```