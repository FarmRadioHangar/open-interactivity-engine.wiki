# Open Interactivity Engine

* [Campaign page](https://farmradiohangar.github.io/open-interactivity-engine/)
* [Conceptual overview](https://farmradiohangar.github.io/open-interactivity-engine/concept/index.html)
* [Mockup](https://farmradiohangar.github.io/open-interactivity-engine/mockup/index.html)

## Channels
A _channel_ is a means for uni- or bidirectional communication with an _audience_. Each channel is an interface which defines a set of operations. Together, these operations determine the capabilities of the channel.

```d
interface SmsChannel
{
    void sendSms(Audience recipients, Content message);
}
```

## Features 
_Features_ are configurable units of functionality that can be added to radio _campaigns_. Channels are the communication link between the audience and a campaign feature. Multiple channels may be available for one feature.

## Campaigns
Interactive radio _campaigns_ are schedulable and automated activities of audience interaction to exchange information.

## Content
Information available to campaigns for exchange over a channel is know as _content_. Content is available in different _formats_ and _languages_. Examples of formats are text, audio, and video. Instances of data which renders content in a specific format and in a specific language are referred to as _representations_ of that content.

```d
class ContentRep
{
    // ...

    private ContentFormat format;
    private Language lang;
}

class Content
{
    // ...

    private ContentRep[] representations;
}
```

### Media types
Content formats conform to the RFC 6838 [Media Type](https://www.iana.org/assignments/media-types/media-types.xhtml) (also know as MIME type) specification.

```d
enum MediaType
{
    AudioMpeg,
    TextPlain,
    TextHtml,

    // ...
}

interface ContentFormat
{
    static pure MediaType mediaType();
}

class TextFormat : ContentFormat
{
    static pure MediaType mediaType() 
    { 
        return MediaType.TextPlain; 
    }
}

class Mp3Format : ContentFormat
{
    static pure MediaType mediaType() 
    { 
        return MediaType.AudioMpeg; 
    }
}
```

## Adapters
An _adapter_ implements a channel interface against a specific backend, service or platform.

```d
module nexmo_sms;

class NexmoSmsAdapter : SmsChannel
{
    void sendSms(Audience recipients, Content message)
    {
        // code that talks to Nexmo's API
    }
}
```

## Audience
An _audience_ is a group of people who have been engaged to participate in a campaign. The audience interacts with the features of a campaign over a channel.