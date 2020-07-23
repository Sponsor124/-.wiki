retriedList  : =  make ([] สตริง , 0 )
	retriedCount  : =  1

	สำหรับ _ , ch  : =  range  * chList {
		shardID  : =  getShardID ( ch . DiscordID )
		_ , err  =  dgs [ shardID ] ChannelMessageSendEmbed ( ch . DiscordID , ฝัง )
		resp , err  : =  dgs [ shardID ] ChannelMessageSendComplex ( ch . DiscordID , msgData )
		ถ้า ผิดพลาด ! =  ศูนย์ {
			retriedList  =  ผนวก ( retriedList , ch . DiscordID )
		}

		ถ้า ฝัง รูปภาพ ==  ไม่มี {
			ที่ = รับผิดชอบ ไฟล์แนบ [ 0 ]
			ฝัง รูปภาพ =  & discordgo MessageEmbedImage {
				URL :       ที่ URL ,
				ProxyURL : ที่ ProxyURL ,
				ความสูง :    ที่ ความสูง ,
				ความกว้าง :     ที่ ความกว้าง ,
			}
			CA ชุด ( fmt . sprintf ( "chart-% s" , ในขณะนี้ . รูปแบบ ( "Jan2" )) ฝัง . ภาพ , 36 * เวลา . ชั่วโมง )
			CA ตั้งค่า ( "ฝัง" , ฝัง , 30 * เวลา . นาที )
			dgs [ shardID ] ChannelMessageEditEmbed ( ch . DiscordID , resp . ID , ฝัง )
		}
		เวลา การนอนหลับ ( 100  *  เวลา . มิลลิวินาที )
	}

@@ -181,8 +251,7 @@ ข้อผิดพลาด func BroadcastSubs () {
			หยุดพัก
		}
	}
	ตอนนี้ = เวลา ตอนนี้ ()
	ตอนนี้ = ตอนนี้ ใน ( loc )
	ตอนนี้ = เวลา ตอนนี้ () ใน ( loc )
	fmt printf ( "ออกอากาศสำเร็จรูปที่% s \ n " , ในขณะนี้ . รูปแบบ ( เวลา . แสตมป์ ))
	err  =  stampBroadcastDate ()
	ถ้า ผิดพลาด ! =  ศูนย์ {
@@ -276,3 +345,127 @@ func getShardID (สตริง channelID) int {
	shardID  : = ( gid  >>  22 ) %  uint64 ( cfg . ShardCount )
	ส่งคืน int ( shardID )