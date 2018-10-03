package pool
import "github.com/mediocregopher/radix.v2/pool"

Package pool implements a connection pool for redis connections which is thread-safe.

Basic usage
The basic use-case is to create a pool and then pass that pool amongst multiple go-routines, each of which can use it safely. To retrieve a connection you use Get, and to return the connection to the pool when you're done with it you use Put.

p, err := pool.New("tcp", "localhost:6379", 10)
if err != nil {
	// handle error
}

// In another go-routine

conn, err := p.Get()
if err != nil {
	// handle error
}

if conn.Cmd("SOME", "CMD").Err != nil {
	// handle error
}

p.Put(conn)
Options
Various options can be sent to NewCustom to modify the behavior of the pool. Be default, the pool pings a connection every 10/size seconds, creates an unlimited amount of new connections and does not buffer created connections if the pool is full. Each of these can be modified by sending one or more Opt functions to NewCustom.

Shortcuts
If you're doing multiple operations you may find it useful to defer the Put right after retrieving a connection, so that you don't have to always remember to do so

conn, err := p.Get()
if err != nil {
	// handle error
}
defer p.Put(conn)

if conn.Cmd("SOME", "CMD").Err != nil {
	// handle error
}

if conn.Cmd("SOME", "OTHER", "CMD").Err != nil {
	// handle error
}
Additionally there is the Cmd method on Pool, which handles Get-ing and Put-ing for you in the case of only wanting to execute a single command

r := p.Cmd("SOME", "CMD")
if r.Err != nil {
	// handle error
}
Custom connections
Sometimes it's necessary to run some code on each connection in a pool upon its creation, for example in the case of AUTH. This can be done with NewCustom, like so

df := func(network, addr string) (*redis.Client, error) {
	client, err := redis.Dial(network, addr)
	if err != nil {
		return nil, err
	}
	if err = client.Cmd("AUTH", "SUPERSECRET").Err; err != nil {
		client.Close()
		return nil, err
	}
	return client, nil
}
p, err := pool.NewCustom("tcp", "127.0.0.1:6379", 10, df)
Index
Variables
type DialFunc
type Opt
func CreateLimit(headroom int, createInterval time.Duration) Opt
func GetTimeout(timeout time.Duration) Opt
func OnFullBuffer(size int, drainInterval time.Duration) Opt
func PingInterval(d time.Duration) Opt
type Pool
func New(network, addr string, size int) (*Pool, error)
func NewCustom(network, addr string, size int, df DialFunc, os ...Opt) (*Pool, error)
func (p *Pool) Avail() int
func (p *Pool) Cmd(cmd string, args ...interface{}) *redis.Resp
func (p *Pool) Empty()
func (p *Pool) Get() (*redis.Client, error)
func (p *Pool) Put(conn *redis.Client)
Package Files
doc.go opts.go pool.go

Variables
var (

    // ErrGetTimeout is returned from Get when a GetTimeout was specified and
    // that time was hit.
    ErrGetTimeout = errors.New("get timed out")
)
type DialFunc
type DialFunc func(network, addr string) (*redis.Client, error)
DialFunc is a function which can be passed into NewCustom

type Opt
type Opt func(*opts)
Opt is an optional behavior which can be applied to the NewCustom function to effect a Pool's behavior

func CreateLimit
func CreateLimit(headroom int, createInterval time.Duration) Opt
CreateLimit effects the Pool's create behavior when the pool is empty. The effect is to limit any connection creation to at most one every interval after headroom has been exhausted. When a request comes in and the pool is empty, new connections will be created as fast as necessary until the headroom is depleated and then any new requests will be blocked until interval happens.

Typically you'll want some headroom over the pool size to allow a burst of traffic to be satisfied as quickly as possible but then limit creation after that initial headroom.

Setting the interval to 0 disables any creation limits. Setting the headroom to 0 disables any headroom and all creation will be limited by the interval.

func GetTimeout
func GetTimeout(timeout time.Duration) Opt
GetTimeout effects the Pool's behavior when it is empty. The effect is to limit the amount of time Get spends waiting for a new connection before timing out and returning ErrGetTimeout.

The timeout does not include the time it takes to dial the new connection since we have no way of cancelling the dial once it has begun.

The default is 0, which disables the timeout.

func OnFullBuffer
func OnFullBuffer(size int, drainInterval time.Duration) Opt
OnFullBuffer effects the Pool's behavior when it is full. The effect is to cause any connection which is being put back into a full pool to be put instead into an overflow buffer which can hold up to the given number of connections. If the overflow buffer is also full then the connection is closed and discarded.

drainInterval specifies the interval at which a drain event happens. On each drain event a connection is removed from the overflow buffer and put into the pool. If the pool is full the connection is closed and discarded.

When Actions are performed with the Pool the connection used may come from either the main pool or the overflow buffer. Connections do _not_ have to wait to be drained into the main pool before they will be used.

func PingInterval
func PingInterval(d time.Duration) Opt
PingInterval specifies the interval at which a ping event happens. On each ping event the Pool calls the PING redis command over one of it's available connections.

Since connections are used in LIFO order, the ping interval * pool size is the duration of time it takes to ping every connection once when the pool is idle.

A shorter interval means connections are pinged more frequently, but also means more traffic with the server.

An interval of 0 disables pinging and is highly discouraged.

type Pool
type Pool struct {

    // The network/address that the pool is connecting to. These are going to be
    // whatever was passed into the New function. These should not be
    // changed after the pool is initialized
    Network, Addr string
    // contains filtered or unexported fields
}
Pool is a connection pool for redis Clients. It will create a small pool of initial connections, and if more connections are needed they will be created on demand. If a connection is Put back and the pool is full it will be closed. A reserve pool is kept alongside the main pool to prevent connection churn. If the main pool is filled, a connection is put into the reserve pool and they're slowly (over 100 seconds) evicted from the reserve.

func New
func New(network, addr string, size int) (*Pool, error)
New creates a new Pool whose connections are all created using redis.Dial(network, addr). The size indicates the maximum number of idle connections to have waiting to be used at any given moment. If an error is encountered an empty (but still usable) pool is returned alongside that error

func NewCustom
func NewCustom(network, addr string, size int, df DialFunc, os ...Opt) (*Pool, error)
NewCustom is like New except you can specify a DialFunc which will be used when creating new connections for the pool. The common use-case is to do authentication for new connections.

func (*Pool) Avail
func (p *Pool) Avail() int
Avail returns the number of connections currently available to be gotten from the Pool using Get. If the number is zero then subsequent calls to Get will be creating new connections on the fly.

func (*Pool) Cmd
func (p *Pool) Cmd(cmd string, args ...interface{}) *redis.Resp
Cmd automatically gets one client from the pool, executes the given command (returning its result), and puts the client back in the pool

func (*Pool) Empty
func (p *Pool) Empty()
Empty removes and calls Close() on all the connections currently in the pool. Assuming there are no other connections waiting to be Put back this method effectively closes and cleans up the pool. The pool cannot be used after Empty is called.

func (*Pool) Get
❖
func (p *Pool) Get() (*redis.Client, error)
Get retrieves an available redis client. If there are none available it will create a new one on the fly

func (*Pool) Put
func (p *Pool) Put(conn *redis.Client)
Put returns a client back to the pool. If the pools are full the client is closed instead. If the client is already closed (due to connection failure or what-have-you) it will not be put back in the pool

Package pool imports 3 packages (graph) and is imported by 65 packages. Updated 4 months ago. Refresh now. Tools for package owners.

package cluster
import "github.com/mediocregopher/radix.v2/cluster"

Package cluster implements an almost drop-in replacement for a normal Client which accounts for a redis cluster setup. It will transparently redirect requests to the correct nodes, as well as keep track of which slots are mapped to which nodes and updating them accordingly so requests can remain as fast as possible.

This package will initially call `cluster slots` in order to retrieve an initial idea of the topology of the cluster, but other than that will not make any other extraneous calls.

All methods on a Cluster are thread-safe, and connections are automatically pooled

Index
Constants
Variables
func CRC16(buf []byte) uint16
func Slot(key string) uint16
type Cluster
func New(addr string) (*Cluster, error)
func NewWithOpts(o Opts) (*Cluster, error)
func (c *Cluster) Close()
func (c *Cluster) Cmd(cmd string, args ...interface{}) *redis.Resp
func (c *Cluster) GetAddrForKey(key string) string
func (c *Cluster) GetEvery() (map[string]*redis.Client, error)
func (c *Cluster) GetEveryAvail() map[string]int
func (c *Cluster) GetForKey(key string) (*redis.Client, error)
func (c *Cluster) Put(conn *redis.Client)
func (c *Cluster) Reset() error
type DialFunc
type Opts
Package Files
cluster.go crc16.go pool.go

Constants
const NumSlots = 16384
NumSlots is the number of slots keys are sharded into in a redis cluster

Variables
var (
    // ErrBadCmdNoKey is an error reply returned when no key is given to the Cmd
    // method
    ErrBadCmdNoKey = errors.New("bad command, no key")
)
func CRC16
func CRC16(buf []byte) uint16
CRC16 returns checksum for a given set of bytes based on the crc algorithm defined for hashing redis keys in a cluster setup

func Slot
func Slot(key string) uint16
Slot returns the cluster slot the given key will fall into, taking into account curly braces within the key as per the spec.

type Cluster
type Cluster struct {

    // This is written to whenever a slot miss (either a MOVED or ASK) is
    // encountered. This is mainly for informational purposes, it's not meant to
    // be actionable. If nothing is listening the message is dropped
    MissCh chan struct{}

    // This is written to whenever the cluster discovers there's been some kind
    // of re-ordering/addition/removal of cluster nodes. If nothing is listening
    // the message is dropped
    ChangeCh chan struct{}
    // contains filtered or unexported fields
}
Cluster wraps a Client and accounts for all redis cluster logic

func New
func New(addr string) (*Cluster, error)
New will perform the following steps to initialize:

- Connect to the node given in the argument

- Use that node to call CLUSTER SLOTS. The return from this is used to build a mapping of slot number -> connection. At the same time any new connections which need to be made are created here.

- *Cluster is returned

At this point the Cluster has a complete view of the cluster's topology and can immediately start performing commands with (theoretically) zero slot misses

func NewWithOpts
func NewWithOpts(o Opts) (*Cluster, error)
NewWithOpts is the same as NewCluster, but with more fine-tuned configuration options. See Opts for more available options

func (*Cluster) Close
func (c *Cluster) Close()
Close calls Close on all connected clients. Once this is called no other methods should be called on this instance of Cluster

func (*Cluster) Cmd
func (c *Cluster) Cmd(cmd string, args ...interface{}) *redis.Resp
Cmd performs the given command on the correct cluster node and gives back the command's reply. The command *must* have a key parameter (i.e. len(args) >= 1). If any MOVED or ASK errors are returned they will be transparently handled by this method.

NOTE if you're doing any lua or scan operations through this method you might save yourself some time and effort by checking out the LuaEval and NewScanner functions in the util package. They properly handle the cluster client being used.

func (*Cluster) GetAddrForKey
func (c *Cluster) GetAddrForKey(key string) string
GetAddrForKey returns the address which would be used to handle the given key in the cluster.

func (*Cluster) GetEvery
func (c *Cluster) GetEvery() (map[string]*redis.Client, error)
GetEvery returns a single *redis.Client per master that the cluster currently knows about. The map returned maps the address of the client to the client itself. If there is an error retrieving any of the clients (for instance if a new connection has to be made to get it) only that error is returned. Each client must be returned back to its pools using Put when through

func (*Cluster) GetEveryAvail
func (c *Cluster) GetEveryAvail() map[string]int
GetEveryAvail returns a mapping of every master address to the results of calling Avail on that instance's Pool instance. See pool.Avail for specifics on what Avail means.

func (*Cluster) GetForKey
func (c *Cluster) GetForKey(key string) (*redis.Client, error)
GetForKey returns the Client which *ought* to handle the given key, based on Cluster's understanding of the cluster topology at the given moment. If the slot isn't known or there is an error contacting the correct node, a random client is returned. The client must be returned back to its pool using Put when through

func (*Cluster) Put
func (c *Cluster) Put(conn *redis.Client)
Put putss the connection back in its pool. To be used alongside any of the Get* methods once use of the redis.Client is done

func (*Cluster) Reset
func (c *Cluster) Reset() error
Reset will re-retrieve the cluster topology and set up/teardown connections as necessary. It begins by calling CLUSTER SLOTS on a random known connection. The return from that is used to re-create the topology, create any missing clients, and close any clients which are no longer needed.

This call is inherently throttled, so that multiple clients can call it at the same time and it will only actually occur once (subsequent clients will have nil returned immediately).

type DialFunc
type DialFunc func(network, addr string) (*redis.Client, error)
DialFunc is a function which can be incorporated into Opts. Note that network will always be "tcp" in Cluster.

type Opts
❖
type Opts struct {

    // Required. The address of a single node in the cluster
    Addr string

    // Read and write timeout which should be used on individual redis clients.
    // Default is to not set the timeout and let the connection use it's
    // default. This will be ignored if the Dialer field is set.
    Timeout time.Duration

    // The size of the connection pool to use for each host. Default is 10
    PoolSize int

    // PoolOpts contain optional Opt's to pass to pool.NewCustom
    PoolOpts []pool.Opt

    // The time which must elapse between subsequent calls to create a new
    // connection pool (on a per redis instance basis) in certain circumstances.
    // The default is 500 milliseconds
    PoolThrottle time.Duration

    // The time which must elapse between subsequent calls to Reset(). The
    // default is 500 milliseconds
    ResetThrottle time.Duration

    // The function which will be used to create connections within the pool for
    // each redis cluster instance. The common use-case is to do authentication
    // for new connections. Defaults to using redis.DialTimeout if not set.
    Dialer DialFunc

    // The maximimum number of times the cluster will allow a command to be
    // redirected to another instance via a MOVED or ASK error before giving up
    // on that command. Defaults to 2.
    MaxRedirectCount int
}
Opts are Options which can be passed in to NewWithOpts. If any are set to their zero value the default value will be used instead

Directories
Path	Synopsis
loadtest	
Package cluster imports 7 packages (graph) and is imported by 23 packages. Updated 4 months ago. Refresh now. Tools for package owners.

package redis
import "github.com/mediocregopher/radix.v2/redis"

Package redis is a simple client for connecting and interacting with a single redis instance.

THE FUNCTIONALITY PROVIDED IN THIS PACKAGE IS NOT THREAD-SAFE. To use a single redis instance amongst multiple go-routines, check out the pool subpackage (http://godoc.org/github.com/mediocregopher/radix.v2/pool)

To import inside your package do:

import "github.com/mediocregopher/radix.v2/redis"
Connecting
Use either Dial or DialTimeout:

client, err := redis.Dial("tcp", "localhost:6379")
if err != nil {
	// handle err
}
Make sure to call Close on the client if you want to clean it up before the end of the program.

Cmd and Resp
The Cmd method returns a Resp, which has methods for converting to various types. Each of these methods returns an error which can either be a connection error (e.g. timeout), an application error (e.g. key is wrong type), or a conversion error (e.g. cannot convert to integer). You can also directly check the error using the Err field:

foo, err := client.Cmd("GET", "foo").Str()
if err != nil {
	// handle err
}

// Checking Err field directly

err = client.Cmd("SET", "foo", "bar", "EX", 3600).Err
if err != nil {
	// handle err
}
Array Replies
The elements to Array replies can be accessed as strings using List or ListBytes, or you can use the Array method for more low level access:

r := client.Cmd("MGET", "foo", "bar", "baz")
if r.Err != nil {
	// handle error
}

// This:
l, _ := r.List()
for _, elemStr := range l {
	fmt.Println(elemStr)
}

// is equivalent to this:
elems, err := r.Array()
for i := range elems {
	elemStr, _ := elems[i].Str()
	fmt.Println(elemStr)
}
Pipelining
Pipelining is when the client sends a bunch of commands to the server at once, and only once all the commands have been sent does it start reading the replies off the socket. This is supported using the PipeAppend and PipeResp methods. PipeAppend will simply append the command to a buffer without sending it, the first time PipeResp is called it will send all the commands in the buffer and return the Resp for the first command that was sent. Subsequent calls to PipeResp return Resps for subsequent commands:

client.PipeAppend("GET", "foo")
client.PipeAppend("SET", "bar", "foo")
client.PipeAppend("DEL", "baz")

// Read GET foo reply
foo, err := client.PipeResp().Str()
if err != nil {
	// handle err
}

// Read SET bar foo reply
if err := client.PipeResp().Err; err != nil {
	// handle err
}

// Read DEL baz reply
if err := client.PipeResp().Err; err != nil {
	// handle err
}
Flattening
Radix will automatically flatten passed in maps and slices into the argument list. For example, the following are all equivalent:

client.Cmd("HMSET", "myhash", "key1", "val1", "key2", "val2")
client.Cmd("HMSET", "myhash", []string{"key1", "val1", "key2", "val2"})
client.Cmd("HMSET", "myhash", map[string]string{
	"key1": "val1",
	"key2": "val2",
})
client.Cmd("HMSET", "myhash", [][]string{
	[]string{"key1", "val1"},
	[]string{"key2", "val2"},
})
Radix is not picky about the types inside or outside the maps/slices, if they don't match a subset of primitive types it will fall back to reflection to figure out what they are and encode them.

Index
Variables
func IsTimeout(r *Resp) bool
func KeyFromArgs(args ...interface{}) (string, error)
type Client
func Dial(network, addr string) (*Client, error)
func DialTimeout(network, addr string, timeout time.Duration) (*Client, error)
func NewClient(conn net.Conn) (*Client, error)
func (c *Client) Close() error
func (c *Client) Cmd(cmd string, args ...interface{}) *Resp
func (c *Client) PipeAppend(cmd string, args ...interface{})
func (c *Client) PipeClear() (int, int)
func (c *Client) PipeResp() *Resp
func (c *Client) ReadResp() *Resp
type Resp
func NewResp(v interface{}) *Resp
func NewRespFlattenedStrings(v interface{}) *Resp
func NewRespIOErr(err error) *Resp
func NewRespSimple(s string) *Resp
func (r *Resp) Array() ([]*Resp, error)
func (r *Resp) Bytes() ([]byte, error)
func (r *Resp) Float64() (float64, error)
func (r *Resp) Int() (int, error)
func (r *Resp) Int64() (int64, error)
func (r *Resp) IsType(t RespType) bool
func (r *Resp) List() ([]string, error)
func (r *Resp) ListBytes() ([][]byte, error)
func (r *Resp) Map() (map[string]string, error)
func (r *Resp) Str() (string, error)
func (r *Resp) String() string
func (r *Resp) WriteTo(w io.Writer) (int64, error)
type RespReader
func NewRespReader(r io.Reader) *RespReader
func (rr *RespReader) Read() *Resp
type RespType
Package Files
client.go doc.go resp.go

Variables
var ErrPipelineEmpty = errors.New("pipeline queue empty")
ErrPipelineEmpty is returned from PipeResp() to indicate that all commands which were put into the pipeline have had their responses read

var (

    // ErrRespNil is returned from methods on Resp like Str, Int, etc... when
    // called on a Resp which is a nil response
    ErrRespNil = errors.New("response is nil")
)
Parse errors

func IsTimeout
func IsTimeout(r *Resp) bool
IsTimeout is a helper function for determining if an IOErr Resp was caused by a network timeout

func KeyFromArgs
func KeyFromArgs(args ...interface{}) (string, error)
KeyFromArgs is a helper function which other library packages which wrap this one might find useful. It takes in a set of arguments which might be passed into Cmd and returns the first key for the command. Since radix supports complicated arguments (like slices, slices of slices, maps, etc...) this is not always as straightforward as it might seem, so this helper function is provided.

An error is returned if no key can be determined

type Client
type Client struct {

    // The network/address of the redis instance this client is connected to.
    // These will be whatever strings were passed into the Dial function when
    // creating this connection
    Network, Addr string

    // These define the max time to spend blocking on read/write connections
    // during commands. These should not be set to zero if they were ever not
    // zero. These may be set after the Client is initialized, but not while any
    // methods are being called. DialTimeout will set both of these to its
    // passed in value.
    ReadTimeout, WriteTimeout time.Duration

    // The most recent network error which occurred when either reading
    // or writing. A critical network error is basically any non-application
    // level error, e.g. a timeout, disconnect, etc... Close is automatically
    // called on the client when it encounters a critical network error
    //
    // NOTE: The ReadResp method does *not* consider a timeout to be a critical
    // network error, and will not set this field in the event of one. Other
    // methods which deal with a command-then-response (e.g. Cmd, PipeResp) do
    // set this and close the connection in the event of a timeout
    LastCritical error
    // contains filtered or unexported fields
}
Client describes a Redis client.

func Dial
func Dial(network, addr string) (*Client, error)
Dial connects to the given Redis server.

func DialTimeout
func DialTimeout(network, addr string, timeout time.Duration) (*Client, error)
DialTimeout connects to the given Redis server with the given timeout, which will be used as the read/write timeout when communicating with redis

func NewClient
func NewClient(conn net.Conn) (*Client, error)
NewClient initializes a Client instance with a preexisting net.Conn.

For example, it can be used to open SSL connections to Redis servers:

conn, err := tls.Dial("tcp", addr, &tls.Config{})
client, err := radix.NewClient(conn)
func (*Client) Close
func (c *Client) Close() error
Close closes the connection.

func (*Client) Cmd
func (c *Client) Cmd(cmd string, args ...interface{}) *Resp
Cmd calls the given Redis command.

func (*Client) PipeAppend
func (c *Client) PipeAppend(cmd string, args ...interface{})
PipeAppend adds the given call to the pipeline queue. Use PipeResp() to read the response.

func (*Client) PipeClear
func (c *Client) PipeClear() (int, int)
PipeClear clears the contents of the current pipeline queue, both commands queued by PipeAppend which have yet to be sent and responses which have yet to be retrieved through PipeResp. The first returned int will be the number of pending commands dropped, the second will be the number of pending responses dropped

func (*Client) PipeResp
func (c *Client) PipeResp() *Resp
PipeResp returns the reply for the next request in the pipeline queue. Err with ErrPipelineEmpty is returned if the pipeline queue is empty.

func (*Client) ReadResp
func (c *Client) ReadResp() *Resp
ReadResp will read a Resp off of the connection without sending anything first (useful after you've sent a SUSBSCRIBE command). This will block until a reply is received or the timeout is reached (returning the IOErr). You can use IsTimeout to check if the Resp is due to a Timeout

Note: this is a more low-level function, you really shouldn't have to actually use it unless you're writing your own pub/sub code

type Resp
type Resp struct {

    // Err indicates that this Resp signals some kind of error, either on the
    // connection level or the application level. Use IsType if you need to
    // determine which, otherwise you can simply check if this is nil
    Err error
    // contains filtered or unexported fields
}
Resp represents a single response or message being sent to/from a redis server. Each Resp has a type (see RespType and IsType) and a value. Values can be retrieved using any of the casting methods on this type (e.g. Str)

func NewResp
func NewResp(v interface{}) *Resp
NewResp takes the given value and interprets it into a resp encoded byte stream

func NewRespFlattenedStrings
func NewRespFlattenedStrings(v interface{}) *Resp
NewRespFlattenedStrings is like NewResp except it looks through the given value and converts any types (except slices/maps) into strings, and flatten any embedded slices/maps into a single slice. This is useful because commands to a redis server must be given as an array of bulk strings. If the argument isn't already in a slice/map it will be wrapped so that it is written as a Array of size one

func NewRespIOErr
func NewRespIOErr(err error) *Resp
NewRespIOErr takes an error and creates an IOErr response. Use NewResp instead to create an AppErr response.

func NewRespSimple
func NewRespSimple(s string) *Resp
NewRespSimple is like NewResp except it encodes its string as a resp SimpleStr type, whereas NewResp will encode all strings as BulkStr

func (*Resp) Array
func (r *Resp) Array() ([]*Resp, error)
Array returns the Resp slice encompassed by this Resp. Only valid for a Resp of type Array. If r.Err != nil that will be returned

func (*Resp) Bytes
func (r *Resp) Bytes() ([]byte, error)
Bytes returns a byte slice representing the value of the Resp. Only valid for a Resp of type Str. If r.Err != nil that will be returned.

func (*Resp) Float64
func (r *Resp) Float64() (float64, error)
Float64 returns a float64 representing the value of the Resp. Only valud for a Resp of type Str which represents an actual float. If r.Err != nil that will be returned

func (*Resp) Int
func (r *Resp) Int() (int, error)
Int returns an int representing the value of the Resp. For a Resp of type Int the integer value will be returned directly. For a Resp of type Str the string will attempt to be parsed as a base-10 integer, returning the parsing error if any. If r.Err != nil that will be returned

func (*Resp) Int64
func (r *Resp) Int64() (int64, error)
Int64 is like Int, but returns int64 instead of Int

func (*Resp) IsType
func (r *Resp) IsType(t RespType) bool
IsType returns whether or or not the reply is of a given type

isStr := r.IsType(redis.Str)
Multiple types can be checked at the same time by or'ing the desired types

isStrOrInt := r.IsType(redis.Str | redis.Int)
func (*Resp) List
func (r *Resp) List() ([]string, error)
List is a wrapper around Array which returns the result as a list of strings, calling Str() on each Resp which Array returns. Any errors encountered are immediately returned. Any Nil replies are interpreted as empty strings

func (*Resp) ListBytes
func (r *Resp) ListBytes() ([][]byte, error)
ListBytes is a wrapper around Array which returns the result as a list of byte slices, calling Bytes() on each Resp which Array returns. Any errors encountered are immediately returned. Any Nil replies are interpreted as nil

func (*Resp) Map
func (r *Resp) Map() (map[string]string, error)
Map is a wrapper around Array which returns the result as a map of strings, calling Str() on alternating key/values for the map. All value fields of type Nil will be treated as empty strings, keys must all be of type Str

func (*Resp) Str
func (r *Resp) Str() (string, error)
Str is a wrapper around Bytes which returns the result as a string instead of a byte slice

func (*Resp) String
func (r *Resp) String() string
String returns a string representation of the Resp. This method is for debugging, use Str() for reading a Str reply

func (*Resp) WriteTo
func (r *Resp) WriteTo(w io.Writer) (int64, error)
WriteTo writes the resp encoded form of the Resp to the given writer, implementing the WriterTo interface

type RespReader
type RespReader struct {
    // contains filtered or unexported fields
}
RespReader is a wrapper around an io.Reader which will read Resp messages off of the io.Reader

func NewRespReader
func NewRespReader(r io.Reader) *RespReader
NewRespReader creates and returns a new RespReader which will read from the given io.Reader. Once passed in the io.Reader shouldn't be read from by any other processes

func (*RespReader) Read
func (rr *RespReader) Read() *Resp
ReadResp attempts to read a message object from the given io.Reader, parse it, and return a Resp representing it

type RespType
type RespType int
RespType is a field on every Resp which indicates the type of the data it contains

const (
    SimpleStr RespType = 1 << iota
    BulkStr
    IOErr  // An error which prevented reading/writing, e.g. connection close
    AppErr // An error returned by redis, e.g. WRONGTYPE
    Int
    Array
    Nil

    // Str combines both SimpleStr and BulkStr, which are considered strings to
    // the Str() method.  This is what you want to give to IsType when
    // determining if a response is a string
    Str = SimpleStr | BulkStr

    // Err combines both IOErr and AppErr, which both indicate that the Err
    // field on their Resp is filled. To determine if a Resp is an error you'll
    // most often want to simply check if the Err field on it is nil
    Err = IOErr | AppErr
)
Different RespTypes. You can check if a message is of one or more types using the IsType method on Resp
