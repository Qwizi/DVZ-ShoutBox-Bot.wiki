* Create new file `YourCommand.php` in `inc/plugins/qwizi/Commands/` directory
* Use base template
```php
<?php
class Qwizi_DVZSB_Commands_YourCommand implements Qwizi_DVZSB_Commands_Base
{
    private $bot;

    public function __construct(Qwizi_DVZSB_Bot $bot)
    {
        $this->bot = $bot;
    }

    public function getBot()
    {
        return $this->bot;
    }

    public function doSomeThink($user, $target)
    {
        $error = [];
        $mybb = $this->bot->getMybb();
        $db = $this->bot->getDB();

        if (empty($error)) {
            $this->bot->shout("Its WORK!");
            $this->bot->rebuildSettings();
        } else {
            $this->bot->shout($error['msg']);
        }
    }

    public function doAction($data)
    {
        if ($this->bot->accessMod()) {
            if (preg_match('/^\\' . $this->bot->settings('commands_prefix') . preg_quote('yourcommand') . '[\s]+(.*)$/', $data['text'], $matches)) {
                $target = $this->bot->getUserInfoFromUsername($matches[1]);
                $user = $this->bot->getUserInfoFromUid($data['uid']);
                $this->doSomeThink($user, $target);
            }
        }
    }
}
```

* Add command in acp