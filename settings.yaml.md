```yaml
handle: Content\Settings
type: global
name: Settings

primaryNavigation:
    label: Content
    icon: octo-icon-file
    iconSvg: modules/tailor/assets/images/tailor-icon.svg
    order: 95

navigation:
    parent: Content\Settings
    icon: icon-cog
    order: 300

fields:
    contact_title:
        label: Title
        type: text
        span: full
        tab: Contacts
        default: Do you have a question or are interested in a flat or commercial space?

    contact_text:
        label: Text
        type: textarea
        size: small
        span: full
        tab: Contacts
        default: Feel free to contact us. We are ready to help you with anything you need to know.

    contact_button:
        type: repeater
        label: Button
        prompt: Add button
        maxItems: 1
        span: full
        tab: Contacts
        form:
            fields:
                _mixin:
                    type: mixin
                    source: Button

    contacts:
        type: nesteditems
        prompt: Add contact
        tab: Contacts
        span: full
        form:
            fields:
                title:
                    label: Contact name
                    type: text
                    span: full
                phone:
                    label: Phone number
                    type: text
                    span: left
                email:
                    label: Email
                    type: text
                    span: right

    social_links:
        type: mixin
        source: Fields\SocialLinks
        tab: Social Media

    use_dark_mode_logo:
        label: Use Dark Logo
        type: switch
        tab: Logo
        span: full

    logo:
        label: Logo
        type: fileupload
        mode: image
        maxFiles: 1
        span: auto
        tab: Logo

    logo_dark:
        label: Dark Logo
        type: fileupload
        mode: image
        maxFiles: 1
        span: auto
        tab: Logo
        trigger:
            action: show
            field: use_dark_mode_logo
            condition: checked

    cta_sections:
        type: repeater
        prompt: Add CTA Section
        tab: CTA Sections
        span: full
        maxItems: 2
        form:
            fields:
                section_visibility:
                    label: Display Section
                    type: switch
                    default: true
                    span: full
                background_image:
                    label: Background Image
                    type: fileupload
                    mode: image
                    maxFiles: 1
                    span: full
                title:
                    label: Title
                    type: text
                    span: full
                content:
                    label: Content
                    type: textarea
                    size: large
                    span: full
                buttons:
                    type: repeater
                    label: Buttons
                    prompt: Add Button
                    maxItems: 2
                    span: full
                    form:
                        fields:
                            _mixin:
                                type: mixin
                                source: Button

    meta_title:
        label: Meta Title
        tab: Meta
        span: auto
        type: text

    meta_company:
        label: Company Name
        tab: Meta
        span: auto
        type: text

    meta_image:
        label: Meta Image
        type: fileupload
        mode: image
        maxFiles: 1
        span: auto
        tab: Meta

    meta_description:
        label: Meta Description
        size: large
        span: auto
        type: textarea
        tab: Meta

    meta_keywords:
        label: Meta Keywords
        type: taglist
        mode: array
        tab: Meta
        span: auto

    object_manager_photo:
        label: Manager's Photo
        type: fileupload
        mode: image
        maxFiles: 1
        span: left
        tab: Object Manager

    object_manager_name:
        label: Manager's Name
        type: text
        span: left
        tab: Object Manager

    object_manager_position:
        label: Manager's Position
        type: text
        span: right
        tab: Object Manager

    object_manager_phone:
        label: Phone Number
        type: text
        span: left
        tab: Object Manager

    object_manager_email:
        label: Email
        type: text
        span: right
        tab: Object Manager

    agent_photo:
        label: Agent's Photo
        type: fileupload
        mode: image
        maxFiles: 1
        span: left
        tab: Contact Person

    section_image:
        label: Section Image
        type: fileupload
        mode: image
        maxFiles: 1
        span: right
        tab: Contact Person

    agent_name:
        label: Agent's Name
        type: text
        span: left
        tab: Contact Person

    agent_position:
        label: Agent's Position
        type: text
        span: right
        tab: Contact Person

    agent_phone:
        label: Phone
        type: text
        span: left
        tab: Contact Person

    agent_email:
        label: Email
        type: text
        span: right
        tab: Contact Person