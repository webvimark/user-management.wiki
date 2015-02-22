Let's say you want to have profile for your users with following fields

```php
name: string,
info: text,

```

stored in "user_profile" table. 


1) Create migration
--

Do not forget to add foreign key for "user" table

```php
<?php

use yii\db\Migration;

class m150219_211721_create_user_profile extends Migration
{
	public function safeUp()
	{
		$tableOptions = null;
		if ( $this->db->driverName === 'mysql' )
		{
			$tableOptions = 'CHARACTER SET utf8 COLLATE utf8_general_ci ENGINE=InnoDB';
		}

		$this->createTable('user_profile', [
			'id'      => 'pk',
			'user_id' => 'int',

			'name'    => 'string',
			'info'    => 'text',

			'created_at' => 'int',
			'updated_at' => 'int',
		], $tableOptions);


		$this->addForeignKey('fk_user_profile_user_id', 'user_profile', 'user_id', 'user', 'id', 'CASCADE', 'CASCADE');
	}

	public function safeDown()
	{
		$this->dropForeignKey('fk_user_profile_user_id', 'user_profile');

		$this->dropTable('user_profile');
	}
}


```

2) Generate model via gii
--

```php
<?php

namespace app\models;

use webvimark\modules\UserManagement\models\User;
use Yii;
use yii\behaviors\TimestampBehavior;

/**
 * This is the model class for table "user_profile".
 *
 * @property integer $id
 * @property integer $user_id
 * @property string $name
 * @property string $info
 * @property integer $created_at
 * @property integer $updated_at
 *
 * @property User $user
 */
class UserProfile extends \yii\db\ActiveRecord
{
	/**
	* @inheritdoc
	*/
	public static function tableName()
	{
		return 'user_profile';
	}

	/**
	* @inheritdoc
	*/
	public function behaviors()
	{
		return [
			TimestampBehavior::className(),
		];
	}

	/**
	* @inheritdoc
	*/
	public function rules()
	{
		return [
			[['user_id'], 'integer'],
			[['info'], 'string'],
			[['name'], 'string', 'max' => 255],
			[['name'], 'trim']
		];
	}

	/**
	* @inheritdoc
	*/
	public function attributeLabels()
	{
		return [
			'id' => Yii::t('app', 'ID'),
			'user_id' => Yii::t('app', 'User'),
			'name' => Yii::t('app', 'Name'),
			'info' => Yii::t('app', 'Info'),
			'created_at' => Yii::t('app', 'Created'),
			'updated_at' => Yii::t('app', 'Updated'),
		];
	}

	/**
	* @return \yii\db\ActiveQuery
	*/
	public function getUser()
	{
		return $this->hasOne(User::className(), ['id' => 'user_id']);
	}
}


```

3) Create custom RegistrationForm class
--

Let's name it *RegistrationFormWithProfile*

```php
<?php

namespace app\models;


use webvimark\modules\UserManagement\models\forms\RegistrationForm;
use webvimark\modules\UserManagement\models\User;
use webvimark\modules\UserManagement\UserManagementModule;
use yii\helpers\ArrayHelper;
use Yii;

class RegistrationFormWithProfile extends RegistrationForm
{
	public $name;
	public $info;

	/**
	 * @return array
	 */
	public function rules()
	{
		return ArrayHelper::merge(parent::rules(), [
			[['name', 'info'], 'required'],
			[['info'], 'string'],
			[['name'], 'string', 'max' => 255],
			[['name', 'info'], 'trim'],
			[['name', 'info'], 'purgeXSS'],
		]);
	}

	/**
	 * @return array
	 */
	public function attributeLabels()
	{
		return ArrayHelper::merge(parent::attributeLabels(), [
			'name'=>Yii::t('app', 'Name'),
			'info'=>Yii::t('app', 'Info'),
		]);
	}


	/**
	 * Look in parent class for details
	 *
	 * @param User $user
	 */
	protected function saveProfile($user)
	{
		$model = new UserProfile();

		$model->user_id = $user->id;

		$model->name = $this->name;
		$model->info = $this->info;

		$model->save(false);
	}
}
```

4) In module config

```php
	'user-management' => [
                ...

		'registrationFormClass' => 'app\models\RegistrationFormWithProfile',

                ...
	],
```
