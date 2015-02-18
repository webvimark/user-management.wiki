1. Create custom registration form
--

Lets say you'll create it in app/models

```php
<?php
/**
 * @var $this yii\web\View
 */

namespace app\models;


use webvimark\modules\UserManagement\models\User;
use webvimark\modules\UserManagement\UserManagementModule;
use yii\base\Model;
use Yii;

class CustomRegistrationForm extends Model
{
	public $username;

	public $email;
	public $password;
	public $repeat_password;
	public $captcha;

	/**
	 * @inheritdoc
	 */
	public function rules()
	{
		return [
			['captcha', 'captcha', 'captchaAction'=>'/user-management/auth/captcha'],

			[['email', 'password', 'repeat_password', 'captcha'], 'required'],
			[['email', 'password', 'repeat_password'], 'trim'],

			['email', 'email'],
			['email', 'validateEmailConfirmedUnique'],

			['password', 'string', 'max' => 255],

			['repeat_password', 'compare', 'compareAttribute'=>'password'],
		];
	}


	/**
	 * Check that there is no such confirmed E-mail in the system
	 */
	public function validateEmailConfirmedUnique()
	{
		if ( $this->email )
		{
			$exists = User::findOne([
				'email'           => $this->email,
				'email_confirmed' => 1,
			]);

			if ( $exists AND $exists->id != $this->id )
			{
				$this->addError('email', UserManagementModule::t('front', 'This E-mail already exists'));
			}
		}
	}

	public function attributeLabels()
	{
		return [
			'email'           => 'E-mail',
			'password'        => UserManagementModule::t('front', 'Password'),
			'repeat_password' => UserManagementModule::t('front', 'Repeat password'),
			'captcha'         => UserManagementModule::t('front', 'Captcha'),
		];
	}

	/**
	 * @param bool $performValidation
	 *
	 * @return bool|User
	 */
	public function registerUser($performValidation = true)
	{
		if ( $performValidation AND !$this->validate() )
		{
			return false;
		}

		$user = new User();

		$user->status   = User::STATUS_INACTIVE;
		$user->username = $this->email;
		$user->email    = $this->email;
		$user->password = $this->password;

		if ( $user->save(false) )
		{
			$this->sendEmail($user);

			return $user;
		}
		else
		{
			$this->addError('username', UserManagementModule::t('front', 'Login has been taken'));
		}
	}

	/**
	 * @param User $user
	 *
	 * @return bool
	 */
	public function sendEmail($user)
	{
		$user->generateConfirmationToken();
		$user->save(false);

		return Yii::$app->mailer->compose('/mail/emailConfirmationMail', ['user' => $this->user])
			->setFrom([Yii::$app->params['adminEmail'] => Yii::$app->name . ' robot'])
			->setTo($this->email)
			->setSubject(UserManagementModule::t('front', 'E-mail confirmation for') . ' ' . Yii::$app->name)
			->send();
	}
} 
```

2. In your config file in _modules_ section
--

```php
'user-management' => [
		...

		'registrationFormClass'=>'app\models\CustomRegistrationForm',

		...
	],
```

3. Create theme for registration view
--