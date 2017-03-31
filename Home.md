Mojo-Callfire Synopsis

```
use Mojo::Callfire;

$ENV{MOJO_CALLFIRE_USERNAME}='xxx';
$ENV{MOJO_CALLFIRE_PASSWORD}='xxx';

my $cf = Mojo::Callfire->new(username => 'xxx', password => 'xxx');

$cf->calls->on(send => sub {
  my ($calls, $ua, $tx) = @_;
  say $tx->res->body;
  Mojo::IOLoop->singleton->stop;
});

$cf->calls->send(
  {
    defaultMachineMessage => "ADM: Mojo Callfire Calls Send Machine",
    defaultLiveMessage => "LIVE: Mojo Callfire Calls Send Live"
  },
  [
    {phoneNumber=>"xxx"}
  ]
);

Mojo::IOLoop->singleton->start unless Mojo::IOLoop->singleton->is_running'`
```