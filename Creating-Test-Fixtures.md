With the [Twitch CLI](https://github.com/twitchdev/twitch-cli) installed, run the following:

## EventSub
```console
$ twitch event trigger channel.ban > Tests/Fixtures/channel-ban.json
$ twitch event trigger channel.channel_points_custom_reward.add > Tests/Fixtures/channel-channel_points_custom_reward-add.json
$ twitch event trigger channel.channel_points_custom_reward.remove > Tests/Fixtures/channel-channel_points_custom_reward-remove.json
$ twitch event trigger channel.channel_points_custom_reward.update > Tests/Fixtures/channel-channel_points_custom_reward-update.json
$ twitch event trigger channel.channel_points_custom_reward_redemption.add > Tests/Fixtures/channel-channel_points_custom_reward_redemption-add.json
$ twitch event trigger channel.channel_points_custom_reward_redemption.update > Tests/Fixtures/channel-channel_points_custom_reward_redemption-update.json
$ twitch event trigger channel.charity_campaign.donate > Tests/Fixtures/channel-charity_campaign-donate.json
$ twitch event trigger channel.charity_campaign.progress > Tests/Fixtures/channel-charity_campaign-progress.json
$ twitch event trigger channel.charity_campaign.start > Tests/Fixtures/channel-charity_campaign-start.json
$ twitch event trigger channel.charity_campaign.stop > Tests/Fixtures/channel-charity_campaign-stop.json
$ twitch event trigger channel.cheer > Tests/Fixtures/channel-cheer.json
$ twitch event trigger channel.follow > Tests/Fixtures/channel-follow.json
$ twitch event trigger channel.goal.begin > Tests/Fixtures/channel-goal-begin.json
$ twitch event trigger channel.goal.end > Tests/Fixtures/channel-goal-end.json
$ twitch event trigger channel.goal.progress > Tests/Fixtures/channel-goal-progress.json
$ twitch event trigger channel.hype_train.begin > Tests/Fixtures/channel-hype_train-begin.json
$ twitch event trigger channel.hype_train.end > Tests/Fixtures/channel-hype_train-end.json
$ twitch event trigger channel.hype_train.progress > Tests/Fixtures/channel-hype_train-progress.json
$ twitch event trigger channel.moderator.add > Tests/Fixtures/channel-moderator-add.json
$ twitch event trigger channel.moderator.remove > Tests/Fixtures/channel-moderator-remove.json
$ twitch event trigger channel.poll.begin > Tests/Fixtures/channel-poll-begin.json
$ twitch event trigger channel.poll.end > Tests/Fixtures/channel-poll-end.json
$ twitch event trigger channel.poll.progress > Tests/Fixtures/channel-poll-progress.json
$ twitch event trigger channel.prediction.begin > Tests/Fixtures/channel-prediction-begin.json
$ twitch event trigger channel.prediction.end > Tests/Fixtures/channel-prediction-end.json
$ twitch event trigger channel.prediction.lock > Tests/Fixtures/channel-prediction-lock.json
$ twitch event trigger channel.prediction.progress > Tests/Fixtures/channel-prediction-progress.json
$ twitch event trigger channel.raid > Tests/Fixtures/channel-raid.json
$ twitch event trigger channel.shield_mode.begin > Tests/Fixtures/channel-shield_mode-begin.json
$ twitch event trigger channel.shield_mode.end > Tests/Fixtures/channel-shield_mode-end.json
$ twitch event trigger channel.shoutout.create > Tests/Fixtures/channel-shoutout-create.json
$ twitch event trigger channel.shoutout.receive > Tests/Fixtures/channel-shoutout-receive.json
$ twitch event trigger subscribe > Tests/Fixtures/channel-subscribe.json
$ twitch event trigger gift > Tests/Fixtures/channel-subscribe-gift.json
$ twitch event trigger channel.subscription.end > Tests/Fixtures/channel-subscription-end.json
$ twitch event trigger channel.subscription.gift > Tests/Fixtures/channel-subscription-gift.json
$ twitch event trigger channel.subscription.message > Tests/Fixtures/channel-subscription-message.json
$ twitch event trigger channel.unban > Tests/Fixtures/channel-unban.json
$ twitch event trigger channel.update > Tests/Fixtures/channel-update.json
$ twitch event trigger drop.entitlement.grant > Tests/Fixtures/drop-entitlement-grant.json
$ twitch event trigger extension.bits_transaction.create > Tests/Fixtures/extension-bits_transaction-create.json
$ twitch event trigger stream.offline > Tests/Fixtures/stream-offline.json
$ twitch event trigger stream.online > Tests/Fixtures/stream-online.json
$ twitch event trigger user.authorization.grant > Tests/Fixtures/user-authorization-grant.json
$ twitch event trigger user.authorization.revoke > Tests/Fixtures/user-authorization-revoke.json
```