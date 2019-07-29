* Create new file `YourCommand.php` in `inc/plugins/qwizi/Commands/` directory
* Use base template
```php
<?php

class Qwizi_DVZSB_Commands_YourCommand extends Qwizi_DVZSB_Commands_Base
{
    public function doAction($data)
    {
        if ($data['text'] == $this->bot->settings('commands_prefix') . $data['command']) {
           $mybb = $this->bot->getMybb();
           $db = $this->bot->getDB();

           // DO SOMETHINK

            $this->message = $command;

            $this->shout();
        }
    }
}
```

* Add command in acp